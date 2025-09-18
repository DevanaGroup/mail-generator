# 🚀 WCS Lead Processing System

Sistema de processamento de leads com geração de conteúdo personalizado usando IA (ChatGPT).

## 📋 Visão Geral

O WCS Lead Processing System é uma aplicação web completa que:
- **Processa planilhas Excel** com dados de leads
- **Mantém todas as colunas originais** da planilha de entrada
- **Gera conteúdo personalizado** usando ChatGPT
- **Adiciona apenas 2 colunas**: `Conteúdo` e `Status`
- **Interface web moderna** e intuitiva

## 🏗️ Arquitetura

- **Backend**: Python + FastAPI
- **Frontend**: React + Vite + Material-UI
- **IA**: OpenAI ChatGPT API
- **Processamento**: Pandas + OpenPyXL

## 📁 Estrutura do Projeto

```
wcs/
├── server.py                 # Servidor FastAPI
├── requirements.txt          # Dependências Python
├── venv_new/                # Ambiente virtual Python
├── frontend/                # Aplicação React
│   ├── src/
│   │   ├── components/      # Componentes React
│   │   ├── services/        # Serviços de API
│   │   └── hooks/          # Hooks personalizados
│   ├── package.json         # Dependências Node.js
│   └── vite.config.js       # Configuração Vite
├── COMO_INICIAR.md          # Instruções de inicialização
├── COMO_USAR.md             # Manual de uso
└── README.md               # Este arquivo
```

## 🚀 Início Rápido

### 1. Iniciar o Sistema
```bash
# Backend
cd "/Volumes/SSD 1/Belgos/Conteúdo Pyton/src/clientes/wcs"
source venv_new/bin/activate
python3 server.py

# Frontend (em outro terminal)
cd frontend
npm run dev
```

### 2. Acessar a Aplicação
- **Interface Web**: http://localhost:5173/
- **API Backend**: http://localhost:8000/
- **Documentação API**: http://localhost:8000/docs

## 📖 Documentação

- **[COMO_INICIAR.md](COMO_INICIAR.md)** - Instruções detalhadas para iniciar o sistema
- **[COMO_USAR.md](COMO_USAR.md)** - Manual completo de uso da aplicação

## ✨ Funcionalidades

### ✅ Upload e Processamento
- Upload de planilhas Excel (.xlsx)
- Mapeamento dinâmico de colunas
- Validação de dados
- Preview dos dados carregados

### ✅ Geração de Conteúdo
- Integração com ChatGPT
- Prompts personalizáveis
- Configurações de IA ajustáveis
- Modo de simulação para desenvolvimento

### ✅ Interface Moderna
- Design responsivo
- Componentes Material-UI
- Feedback visual em tempo real
- Dashboard de processamento

### ✅ Preservação de Dados
- Mantém todas as colunas originais
- Preserva nomes das colunas
- Adiciona apenas colunas essenciais
- Suporte a campos personalizados

## 🔧 Configuração

### Variáveis de Ambiente
```bash
# Chave da API OpenAI (opcional)
export OPENAI_API_KEY="sua-chave-aqui"
```

### Modos de Operação
- **Desenvolvimento**: Simulação sem API real
- **Produção**: Uso da API OpenAI real

## 🛠️ Tecnologias Utilizadas

### Backend
- **Python 3.13**
- **FastAPI** - Framework web moderno
- **Pandas** - Manipulação de dados
- **OpenPyXL** - Leitura/escrita Excel
- **Uvicorn** - Servidor ASGI

### Frontend
- **React 18** - Biblioteca de interface
- **Vite** - Build tool moderno
- **Material-UI** - Componentes de interface
- **Axios** - Cliente HTTP
- **React Dropzone** - Upload de arquivos

### IA e Processamento
- **OpenAI API** - Geração de conteúdo
- **Pandas** - Processamento de dados
- **CSV/Excel** - Formatos de entrada/saída

## 📊 Fluxo de Processamento

1. **Upload** → Planilha Excel carregada
2. **Mapeamento** → Colunas mapeadas para campos
3. **Validação** → Dados validados
4. **Processamento** → IA gera conteúdo para cada lead
5. **Saída** → Planilha com colunas originais + conteúdo + status

## 🔒 Segurança

- **CORS** configurado para desenvolvimento
- **Validação** de dados de entrada
- **Sanitização** de arquivos uploadados
- **Modo de simulação** para testes seguros

## 🚨 Solução de Problemas

### Problemas Comuns
- **Porta em uso**: Verificar processos rodando
- **Dependências**: Reinstalar requirements
- **API Key**: Configurar chave OpenAI válida
- **Arquivo corrompido**: Verificar formato Excel

### Logs e Debug
- **Backend**: Logs no console
- **Frontend**: Console do navegador (F12)
- **API**: Documentação em /docs

## 🤝 Contribuição

Para contribuir com o projeto:
1. Fork o repositório
2. Crie uma branch para sua feature
3. Faça commit das mudanças
4. Abra um Pull Request

## 📄 Licença

Este projeto é de uso interno da WCS.

## 📞 Suporte

Para suporte técnico:
- Verificar documentação em `COMO_USAR.md`
- Verificar logs do sistema
- Testar com dados de exemplo
- Verificar configurações de rede

---

**Desenvolvido para WCS Lead Processing** 🚀
# mail-generator
