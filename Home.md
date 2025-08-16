# Documentação - WhatsApp Meme Downloader

Bem-vindo à documentação técnica do WhatsApp Meme Downloader, um bot do WhatsApp para download de memes e vídeos de redes sociais.

## 📋 Índice da Documentação

### 🏗️ Arquitetura e Visão Geral
- [**Arquitetura do Sistema**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Architecture) - Visão geral da arquitetura, componentes e infraestrutura

### 🔗 Integrações e Dependências
- [**Integrações Externas**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/External-Integrations) - APIs, serviços externos e dependências

### 💼 Lógica de Negócio
- [**Lógica de Negócio Central**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Business-Logic) - Processos principais, modelo de domínio e regras de negócio

### ⚡ Funcionalidades
- [**Lista de Funcionalidades**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Features) - Visão geral de todas as funcionalidades principais

#### 📁 Documentação Detalhada por Funcionalidade
- [**Bot do WhatsApp**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Feature%E2%80%90Whatsapp%E2%80%90Bot) - Cliente WhatsApp e processamento de comandos
- [**Sistema de Download**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Feature%E2%80%90Download%E2%80%90System) - Download de vídeos de redes sociais
- [**Processamento de Vídeo**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Feature%E2%80%90Video%E2%80%90Processing) - Segmentação e processamento de vídeos
- [**Sistema de Filas**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Feature%E2%80%90Queue%E2%80%90System) - Processamento assíncrono com RabbitMQ
- [**Gerenciamento de Workers**](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Feature%E2%80%90Worker%E2%80%90Managment) - Workers em background para processamento

## 🚀 Como Usar Esta Documentação

Esta documentação foi criada para desenvolvedores que desejam:
- Compreender a arquitetura do sistema
- Contribuir com novas funcionalidades
- Realizar manutenção e debugging
- Integrar o sistema com outros serviços

### 📖 Guia de Leitura Recomendado

1. **Iniciantes**: Comece com [Arquitetura](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Architecture) → [Funcionalidades](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Features)
2. **Desenvolvedores**: [Lógica de Negócio](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Business-Logic) → Funcionalidades específicas
3. **DevOps/Infra**: [Integrações](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/External-Integrations) → [Arquitetura](https://github.com/Xarlie-Xarlie/whatsapp-meme-downloader/wiki/Architecture)

## 🔧 Tecnologias Principais

- **Node.js** - Runtime JavaScript
- **WhatsApp Web.js** - Cliente WhatsApp
- **RabbitMQ** - Sistema de filas
- **Puppeteer** - Web scraping
- **FFmpeg** - Processamento de vídeo
- **Docker** - Containerização

## 📝 Contribuindo com a Documentação

Para manter a documentação atualizada:
1. Cada funcionalidade possui seu próprio arquivo
2. Mantenha os diagramas Mermaid atualizados
3. Documente mudanças na lógica de negócio
4. Atualize integrações quando adicionar/remover dependências