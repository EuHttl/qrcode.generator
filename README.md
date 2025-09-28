# QR Code Generator

Um gerador de QR Codes desenvolvido em Java com Spring Boot que permite criar códigos QR e armazená-los na AWS S3.

## 📋 Sobre o Projeto

Este é um projeto de API REST que gera códigos QR a partir de texto e os armazena na nuvem usando AWS S3. O projeto utiliza arquitetura limpa (Clean Architecture) com separação clara de responsabilidades.

## 🚀 Tecnologias Utilizadas

- **Java 21**
- **Spring Boot 3.5.6**
- **Maven** - Gerenciamento de dependências
- **Google ZXing** - Geração de códigos QR
- **AWS SDK v2** - Integração com Amazon S3
- **Docker** - Containerização

## 🏗️ Arquitetura

O projeto segue os princípios da Clean Architecture com as seguintes camadas:

```
src/main/java/com/euhttl/qrcode/generator/
├── controller/          # Camada de apresentação (REST endpoints)
├── service/            # Camada de aplicação (regras de negócio)
├── ports/              # Interfaces (contratos)
├── infrastructure/     # Implementações concretas (adapters)
└── dto/               # Objetos de transferência de dados
```

## 📦 Dependências Principais

- `spring-boot-starter-web` - Framework web
- `google-zxing` - Geração de códigos QR
- `aws-sdk-s3` - Integração com Amazon S3
- `spring-boot-devtools` - Ferramentas de desenvolvimento

## ⚙️ Configuração

### Variáveis de Ambiente

Configure as seguintes variáveis de ambiente:

```bash
AWS_REGION=us-east-1
AWS_BUCKET_NAME=seu-bucket-s3
```

### Credenciais AWS

Configure suas credenciais AWS usando uma das seguintes opções:

1. **AWS CLI** (recomendado):
```bash
aws configure
```

2. **Variáveis de ambiente**:
```bash
export AWS_ACCESS_KEY_ID=sua-access-key
export AWS_SECRET_ACCESS_KEY=sua-secret-key
```

3. **Arquivo de credenciais** em `~/.aws/credentials`

## 🚀 Como Executar

### Pré-requisitos

- Java 21 ou superior
- Maven 3.6+
- Conta AWS com bucket S3 configurado

### Executando a Aplicação

1. **Clone o repositório**:
```bash
git clone <url-do-repositorio>
cd qrcode.generator
```

2. **Configure as variáveis de ambiente**:
```bash
export AWS_REGION=us-east-1
export AWS_BUCKET_NAME=seu-bucket-s3
```

3. **Execute com Maven**:
```bash
./mvnw spring-boot:run
```

4. **Ou compile e execute**:
```bash
./mvnw clean package
java -jar target/qrcode.generator-0.0.1-SNAPSHOT.jar
```

## 📡 API Endpoints

### POST /qrcode

Gera um código QR a partir de um texto e retorna a URL do arquivo armazenado no S3.

**Request Body**:
```json
{
  "text": "Texto para gerar o QR Code"
}
```

**Response**:
```json
{
  "url": "https://seu-bucket.s3.us-east-1.amazonaws.com/uuid-gerado"
}
```

**Exemplo de uso com curl**:
```bash
curl -X POST http://localhost:8080/qrcode \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello World!"}'
```

## 🐛 Troubleshooting

### Problemas Comuns

1. **Erro de credenciais AWS**:
   - Verifique se as credenciais estão configuradas
   - Confirme se o bucket existe e tem as permissões corretas

2. **Erro de conexão S3**:
   - Verifique a região configurada
   - Confirme se o bucket está acessível

3. **Porta em uso**:
   - A aplicação roda na porta 8080 por padrão
   - Altere com `--server.port=8081` se necessário
