# Reshop DataLog - Produção Food 📊

## 📌 Sobre o Projeto

Dashboard HTA (HTML Application) para visualização e monitoramento de logs do ambiente de **Produção Food** do Reshop. Ferramenta interna de análise de logs e troubleshooting.

## 🎯 Objetivo

Fornecer uma interface gráfica desktop para consulta, filtro e análise de logs do Reshop em ambiente de produção, facilitando o troubleshooting e monitoramento de operações.

## 🚀 Tecnologias Utilizadas

- **HTA** (HTML Application) - Interface desktop Windows
- **HTML5 + CSS3 + JavaScript**
- **Bootstrap 3.3.2** - Framework UI
- **DataTables 1.10.21** - Tabelas interativas
- **Alertify.js 1.13.1** - Notificações e alertas
- **jQuery** - Manipulação DOM e AJAX

## 📁 Estrutura do Projeto

```
reshop-datalog-prod/
├── prodlog.hta             # Aplicação principal
├── css/                    # Estilos customizados
├── js/                     # Scripts JavaScript
└── icons/                  # Ícones da aplicação
    └── linx.ico            # Ícone Linx
```

## 🔧 Funcionalidades

- ✅ Visualização de logs de produção em tempo real
- ✅ Filtros avançados de pesquisa
- ✅ Tabelas ordenáveis e pesquisáveis (DataTables)
- ✅ Notificações visuais (Alertify)
- ✅ Interface responsiva (Bootstrap)
- ✅ Aplicação standalone Windows (HTA)

## 💻 Como Usar

### Pré-requisitos

- **Windows** (HTA é tecnologia Microsoft específica)
- **Internet Explorer 9+** (engine nativa do HTA)
- **Acesso à rede** para consultar logs do ambiente Food
- **Permissões** adequadas para acessar ambiente de produção
- **VPN** (se necessário para acesso aos servidores)

### Opção 1: Executar Diretamente

1. Localizar o arquivo `foodlog.hta`
2. Duplo-clique para abrir
3. A aplicação será executada como programa desktop
4. Interface carregará automaticamente os logs do ambiente Food

### Opção 2: Linha de Comando

```cmd
REM Executar HTA
mshta.exe foodlog.hta

REM Executar com caminho completo
mshta.exe "C:\path\to\reshop-datalog-food\foodlog.hta"
```

### Opção 3: Atalho Desktop

1. Clicar com botão direito em `foodlog.hta`
2. Selecionar **Enviar para > Área de Trabalho (criar atalho)**
3. Renomear para "Reshop Food Logs"
4. (Opcional) Customizar ícone do atalho

### Opção 4: Executar como Administrador

```cmd
REM Se necessário permissões elevadas
runas /user:Administrator "mshta.exe C:\path\to\foodlog.hta"
```

### Acesso Remoto

```powershell
# Via PowerShell Remoting
Invoke-Command -ComputerName SERVER -ScriptBlock {
  Start-Process mshta.exe -ArgumentList "\\network\path\foodlog.hta"
}
```

## 🔐 Ambiente

- **Ambiente**: Produção Food
- **Projeto**: Reshop (Plataforma de Loyalty/Cashback)
- **Setor**: Food & Beverage / Alimentação
- **Propósito**: Monitoramento de logs específicos do segmento alimentício

## ⚙️ Configuração

### Editar Fonte de Dados

A configuração de conexão está nos scripts JavaScript:

```javascript
// js/config.js
const CONFIG = {
  environment: 'food-production',
  apiEndpoint: 'https://api.reshop-food.com/logs',
  refreshInterval: 30000, // 30 segundos
  maxRecords: 500,
  logLevels: ['INFO', 'WARN', 'ERROR', 'FATAL']
};
```

### Customizar Interface

```css
/* css/custom.css */
:root {
  --primary-color: #ff6b6b;
  --secondary-color: #4ecdc4;
  --background-color: #f7f7f7;
}

.log-error {
  background-color: #ffebee;
  color: #c62828;
}
```

### Filtros Predefinidos

```javascript
// js/filters.js
const QUICK_FILTERS = {
  'Erros Críticos': { level: 'ERROR', severity: 'HIGH' },
  'Transações': { category: 'TRANSACTION' },
  'API Calls': { category: 'API' },
  'Últimos 15min': { time: '15m' }
};
```

## 🔗 Projetos Relacionados

- [reshop-datalog](../reshop-datalog) - Dashboard centralizado (todos ambientes)
- [reshop-datalog-prod](../reshop-datalog-prod) - Ambiente de Produção geral
- [reshop-datalog-stage](../reshop-datalog-stage) - Ambiente de Stage/Homologação
- [reshop-sprint](../reshop-sprint) - Dashboard de Sprints
- [reshop-client-docker](../reshop-client-docker) - Cliente Reshop em Docker
- [reshop-client-fake](../reshop-client-fake) - Mock server para testes

## 💡 Conceitos Demonstrados

- **HTA (HTML Application)**: Aplicações desktop Windows usando web tech
- **DataTables**: Tabelas interativas com ordenação e busca
- **Bootstrap 3**: Framework CSS responsivo
- **Alertify.js**: Sistema de notificações visuais
- **jQuery**: Manipulação DOM e AJAX
- **Real-time monitoring**: Atualização automática de logs
- **Log aggregation**: Centralização de logs de múltiplas fontes

## 📊 Funcionalidades Principais

### Visualização de Logs

- ✅ Tabela paginada e ordenável
- ✅ Busca em tempo real
- ✅ Filtros por nível (INFO, WARN, ERROR)
- ✅ Filtros por timestamp
- ✅ Filtros por categoria

### Análise

- ✅ Destaque de erros críticos
- ✅ Contadores de eventos
- ✅ Timeline de eventos
- ✅ Export para CSV/Excel

### Notificações

- ✅ Alertas visuais para erros críticos
- ✅ Notificações sonoras (opcional)
- ✅ Toast notifications

## ⚙️ Melhorias Implementadas

### ✅ Configuração
- **EditorConfig** adicionado para encoding UTF-8
- HTA/HTML/JS/CSS configurados
- Line endings Windows (CRLF)

### ✅ Documentação
- README expandido com 5 formas de executar
- Configuração de fonte de dados documentada
- Customização de interface explicada
- Filtros predefinidos documentados
- Funcionalidades principais listadas
- Conceitos técnicos explicados
- Projetos relacionados listados

## 🚀 Melhorias Futuras

- [ ] Migrar para Electron (cross-platform)
- [ ] Integração com Elasticsearch
- [ ] Dashboard de métricas (Chart.js)
- [ ] Autenticação SSO
- [ ] Export para PDF com gráficos
- [ ] Alertas configuráveis por e-mail
- [ ] Integração com Slack/Teams
- [ ] Machine Learning para detecção de anomalias
- [ ] Dark mode
- [ ] Progressive Web App (PWA)

## 🔗 Links Úteis

- [HTA Documentation](https://docs.microsoft.com/en-us/previous-versions/ms536496(v=vs.85))
- [DataTables](https://datatables.net/)
- [Bootstrap 3](https://getbootstrap.com/docs/3.3/)
- [Alertify.js](https://alertifyjs.com/)
- [jQuery](https://jquery.com/)
- [Electron](https://www.electronjs.org/) - Alternativa moderna

## ⚠️ Observações

- ⚠️ **Windows Only**: HTA só funciona em Windows
- ⚠️ **IE Dependency**: Usa motor do Internet Explorer (obsoleto)
- ⚠️ **Security**: Executar apenas em ambientes confiáveis
- ⚠️ **Windows 11**: Suporte limitado (Edge não suporta HTA)

**💡 Recomendação**: Considere migrar para **Electron** ou aplicação web moderna (React/Vue/Angular).

## 👨‍💻 Autor

Claudio Almeida

## 📅 Contexto

Ferramenta desenvolvida para suporte interno ao projeto Reshop (Linx).  
**Ambiente**: Food Production - Logs específicos do segmento de alimentação.

---
