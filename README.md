# Atividade prática — HTTPS com OpenSSL e Nginx

Servidor web Nginx com acesso HTTPS, usando um certificado digital autoassinado gerado com OpenSSL.

A atividade foi realizada no Windows, sem máquina virtual Linux:

- OpenSSL executado em um container temporário Alpine
- Nginx executado com Docker Compose

## Ambiente

- Windows 10/11
- PowerShell
- Docker Desktop em execução

Verificação do Docker:

```powershell
docker --version
docker compose version
docker run --rm hello-world
```

## Estrutura do projeto

```text
.
├── docker-compose.yml
├── Dockerfile
├── .gitignore
├── README.md
├── nginx/
│   └── default.conf
├── certs/
│   ├── server.crt
│   └── server.key
├── html/
│   └── index.html
└── evidencias/
    ├── https-localhost-4433.png
    └── http-redirect-e-inspecao-openssl.png
```

A chave privada `certs/server.key` permanece apenas na máquina local e não deve ser enviada na entrega.

## Passos executados

### 1. Organização dos arquivos

Foram criados o `Dockerfile`, o `docker-compose.yml`, a página `html/index.html` e a configuração `nginx/default.conf`.

O `Dockerfile` usa a imagem `nginx:alpine` e copia a configuração do Nginx e a página HTML para dentro da imagem.

O Compose publica:

- porta `8080` do Windows → porta `80` do container (HTTP)
- porta `4433` do Windows → porta `443` do container (HTTPS)
- pasta `./certs` montada em `/etc/nginx/certs` somente leitura

### 2. Geração do certificado com OpenSSL

Na raiz do projeto, no PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path .\certs

docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs" alpine:3.22 sh -c 'apk add --no-cache openssl && openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/server.key -out /certs/server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"'
```

Arquivos gerados:

- `certs/server.key` — chave privada
- `certs/server.crt` — certificado autoassinado, válido por 365 dias, com SAN para `localhost` e `127.0.0.1`

Inspeção do certificado:

```powershell
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs,readonly" alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl x509 -in /certs/server.crt -noout -subject -issuer -dates -ext subjectAltName'
```

Resultado observado:

```text
subject=CN=localhost
issuer=CN=localhost
notBefore=Dec 29 01:29:06 2026 GMT
notAfter=Dec 29 01:29:06 2027 GMT
X509v3 Subject Alternative Name:
    DNS:localhost, IP Address:127.0.0.1
```

`subject` e `issuer` são iguais, o que confirma que o certificado é autoassinado.

### 3. Configuração do Nginx

Em `nginx/default.conf`:

- HTTP escuta na porta 80 e redireciona com `301` para `https://localhost:4433`
- HTTPS escuta na porta 443 com SSL/TLS
- certificado: `/etc/nginx/certs/server.crt`
- chave privada: `/etc/nginx/certs/server.key`
- protocolos permitidos: TLS 1.2 e TLS 1.3

### 4. Inicialização

```powershell
docker compose up -d --build
docker compose ps
docker compose logs nginx
```

O container `https-server` ficou em execução, com as portas `8080` e `4433` publicadas.

### 5. Testes

Navegador:

- HTTP: http://localhost:8080 → redireciona para HTTPS
- HTTPS: https://localhost:4433 → a página carrega

O Chrome exibiu o aviso **"Sua conexão não é particular"** (`NET::ERR_CERT_AUTHORITY_INVALID`), esperado para certificado autoassinado.

Linha de comando:

```powershell
curl.exe -I http://localhost:8080
curl.exe -k https://localhost:4433
```

O parâmetro `-k` ignora a validação de confiança do certificado e foi usado somente neste laboratório.

Negociação TLS:

```powershell
docker run --rm alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl s_client -connect host.docker.internal:4433 -servername localhost'
```

O OpenSSL apresentou o certificado `CN=localhost` e o resultado `Verify return code: 18 (self-signed certificate)`.

## Evidências

### Aplicação em https://localhost:4433

![Aplicação aberta em https://localhost:4433](evidencias/https-localhost-4433.png)

### Redirecionamento HTTP → HTTPS e inspeção do certificado

![Teste HTTP para HTTPS e inspeção do certificado com OpenSSL](evidencias/http-redirect-e-inspecao-openssl.png)

## Questões

### 1. Qual é a diferença entre HTTP e HTTPS?

HTTP transmite os dados em texto claro. HTTPS é HTTP sobre TLS: a comunicação é criptografada, a integridade é verificada e o cliente pode autenticar o servidor por meio de um certificado digital.

### 2. Qual é a função da chave privada e do certificado digital nessa configuração?

A chave privada fica no servidor e é usada no handshake TLS para provar a posse da identidade e estabelecer a sessão criptografada. O certificado digital contém a chave pública e os dados de identidade (`CN=localhost`) e é apresentado ao navegador. O Nginx usa os dois arquivos: `server.crt` e `server.key`.

### 3. O que significa dizer que um certificado é autoassinado?

Significa que o próprio titular assinou o certificado, sem uma Autoridade Certificadora externa. Por isso `subject` e `issuer` são iguais (`CN=localhost`).

### 4. Por que o navegador apresenta um alerta ao acessar o servidor, mesmo com HTTPS configurado?

O HTTPS está ativo e a conexão pode estar criptografada, mas o navegador não confia no certificado porque ele não foi emitido por uma CA presente na lista de confiança do sistema. O alerta é de **confiança na identidade**, não de ausência de HTTPS.

### 5. Qual é a diferença entre criptografar a comunicação e validar a identidade do servidor?

Criptografar impede que terceiros leiam ou alterem os dados em trânsito. Validar a identidade confirma que o servidor é realmente quem diz ser. Um certificado autoassinado pode criptografar a sessão e, ainda assim, falhar na validação de identidade.

### 6. Qual é o papel de uma Autoridade Certificadora (CA) na cadeia de confiança?

A CA verifica a identidade do solicitante e assina o certificado. Navegadores e sistemas operacionais confiam em um conjunto de CAs raiz. Se o certificado do servidor encadeia até uma dessas raízes, a identidade é aceita. Sem essa cadeia, o navegador alerta o usuário.

### 7. Por que a chave privada não deve ser compartilhada ou publicada no Git?

Quem possui a chave privada pode se passar pelo servidor, descriptografar sessões comprometidas em alguns cenários e emitir tráfego como se fosse o serviço legítimo. Por isso `server.key` está no `.gitignore` e não deve ir para repositório, mensagem ou entrega pública.

## Encerrar o laboratório

```powershell
docker compose down
```

Os arquivos do projeto e os certificados permanecem na pasta local.
