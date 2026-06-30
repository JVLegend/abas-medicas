# AGENTS.md -- Abas Médicas

Este repositório contém o **Abas Médicas**, extensão Chrome criada e adaptada por **João Victor** para organizar abas abertas a partir da lógica de trabalho médico.

## Objetivo

Transformar a nova aba do Chrome em uma visão clínica das abas abertas, agrupando conteúdos por contexto:

- Prontuário eletrônico
- Operadoras de saúde
- Agenda e teleconsulta
- Congressos e eventos médicos
- Associações médicas
- Publicações e certificações
- Pesquisa e evidência clínica
- Protocolos e medicamentos
- IA e apoio diagnóstico
- Administração clínica

## Diretrizes de Produto

- Usar português do Brasil.
- Escrever para médicos, não para desenvolvedores genéricos.
- Priorizar privacidade, leitura rápida e utilidade em contexto clínico.
- Não adicionar servidor, conta ou telemetria sem decisão explícita.
- Manter o app leve: extensão Chrome pura, Manifest V3, sem build obrigatório.
- Ao adicionar regras de agrupamento, preferir padrões claros por domínio, caminho de URL e título da aba.
- Manter o cockpit clínico com busca, sidebar de grupos, painel Foco agora, Limpeza sugerida e status por aba.
- Status de aba esperados: `Prontuário`, `Resolver`, `Responder`, `Estudar`, `Assistir`, `Revisar` e `Fechar provável`.

## Instalação Local

Carregar a pasta abaixo em `chrome://extensions` com **Developer mode** ativo:

```text
/Users/iaparamedicos/Documents/GitHub/abas-medicas/extension
```

Abrir `extension/index.html` diretamente não lê abas reais, porque `chrome.tabs` só funciona dentro da extensão.

## Arquivos Principais

- `extension/manifest.json`: configuração da extensão.
- `extension/index.html`: estrutura da nova aba.
- `extension/style.css`: temas claro/escuro, layout e tipografia.
- `extension/app.js`: leitura das abas, agrupamento clínico, ações e persistência.
- `extension/background.js`: badge com contagem de abas.
- `README.md`: explicação do produto para médicos e orientações de uso.

## Privacidade

A extensão lê abas abertas via `chrome.tabs` e salva itens de revisão em `chrome.storage.local`. Não enviar dados de abas, pacientes, prontuários ou histórico para serviços externos sem aprovação explícita.
