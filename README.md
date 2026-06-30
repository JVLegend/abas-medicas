# Abas Médicas

**Extensão Chrome criada e adaptada por João Victor para organizar abas abertas com lógica de trabalho médico.**

Abas Médicas transforma a nova aba do Chrome em uma visão clínica das páginas abertas. Em vez de mostrar uma lista genérica de sites, a extensão reconhece padrões comuns da rotina médica e agrupa abas por contexto: prontuário eletrônico, operadoras de saúde, agenda, teleconsulta, congressos, associações médicas, publicações, certificações, protocolos, medicamentos, pesquisa clínica e apoio por IA.

A ideia é simples: quando o médico abre muitas abas durante atendimento, estudo, auditoria, autorização de convênio ou organização de eventos, o navegador vira uma mesa cheia de papéis. O Abas Médicas reorganiza essa mesa automaticamente.

## Autoria

Projeto criado, adaptado e mantido por **João Victor**.

Este repositório é o ponto de partida de uma ferramenta própria, voltada para fluxo de trabalho médico real. A intenção é evoluir continuamente os agrupamentos, a interface, os termos clínicos e os casos de uso conforme a rotina de consultório, hospital, pesquisa e gestão médica.

## Para Quem

- Médicos em consultório ou clínica.
- Médicos que alternam entre prontuário, agenda, teleconsulta e convênios.
- Pesquisadores clínicos que mantêm artigos, guidelines e bases abertas.
- Médicos que acompanham congressos, eventos, sociedades e certificações.
- Profissionais que usam IA como apoio para organização, estudo e documentação clínica.

## O Que Ele Reconhece

- **Prontuário eletrônico**: páginas com sinais de PEP/EHR/EMR, evolução, prescrição, anamnese, paciente, laudo, exame, receita e sistemas clínicos.
- **Operadoras de saúde**: convênios, planos de saúde, TISS, autorização, elegibilidade, glosa, reembolso e portais de operadoras.
- **Agenda e teleconsulta**: calendário, Google Meet, Zoom, Teams e páginas de consulta online.
- **Congressos e eventos médicos**: inscrições, simpósios, jornadas, webinars, workshops e eventos de atualização.
- **Associações médicas**: conselhos, sociedades médicas, CFM/CRM, AMB e entidades de especialidade.
- **Publicações e certificações**: PubMed, periódicos, Lattes, ORCID, educação médica continuada e certificações.
- **Pesquisa e evidência clínica**: guidelines, estudos clínicos, revisões sistemáticas, trials e meta-análises.
- **Protocolos e medicamentos**: condutas, bulas, doses, diretrizes, UpToDate, DynaMed e bases de referência.
- **IA e apoio diagnóstico**: ferramentas de IA usadas para raciocínio, resumo, orientação ou documentação.
- **Administração clínica**: dados públicos, sistemas governamentais, CNES, e-SUS, notas e gestão operacional.

## Recursos

- Agrupamento automático das abas abertas por contexto médico.
- Layout em cockpit com grupos à esquerda, abas no centro e inteligência clínica à direita.
- Painel **Foco agora** com as abas mais relevantes para retomar atendimento, estudo ou gestão.
- Painel **Limpeza sugerida** para duplicadas, excesso de abas, operadoras, comunicação e eventos.
- Status por aba: `Prontuário`, `Resolver`, `Responder`, `Estudar`, `Assistir`, `Revisar` e `Fechar provável`.
- Busca global por prontuário, convênio, guideline, evento ou domínio.
- Tema claro e escuro com preferência salva no navegador.
- Tipografia com fontes de sistema, sem dependência remota, para evitar bloqueios de CSP no Chrome.
- Fontes maiores, cantos arredondados e microanimações leves para leitura confortável em tela de trabalho.
- Lista **Revisar depois** para salvar páginas importantes antes de fechar.
- Detecção de abas duplicadas com ação rápida para manter uma cópia.
- Ações diretas para focar, salvar ou fechar abas.
- Movimento discreto em hover: cards elevam levemente, linhas de abas deslizam e ícones respondem sem distrair.
- Funcionamento local, sem servidor e sem conta.

## Privacidade

O Abas Médicas usa permissões do Chrome para ler as abas abertas e montar a visão clínica localmente. A lista **Revisar depois** fica em `chrome.storage.local`.

Nenhum dado é enviado para servidor externo. A extensão não faz upload de abas, histórico, nomes de pacientes, páginas clínicas ou qualquer conteúdo sensível.

## Instalação Para Teste Local

1. Abra o Chrome em `chrome://extensions`.
2. Ative **Developer mode**.
3. Clique em **Load unpacked**.
4. Selecione a pasta:

```text
/Users/iaparamedicos/Documents/GitHub/abas-medicas/extension
```

5. Abra uma nova aba. A tela do **Abas Médicas** aparecerá lendo suas abas atuais.

Abrir o arquivo `extension/index.html` diretamente no navegador não permite ler abas reais, por limitação de segurança do Chrome. Para testar de verdade, use a instalação como extensão.

## Estrutura do Projeto

```text
extension/
  manifest.json      Configuração da extensão Chrome
  index.html         Estrutura visual da nova aba
  style.css          Temas, layout e tipografia
  app.js             Leitura das abas, agrupamento clínico e interações
  background.js      Badge da extensão com contagem de abas
  icons/             Ícones da extensão
```

## Como Evoluir

Os próximos passos naturais são:

- Adicionar regras específicas para sistemas de prontuário usados no Brasil.
- Melhorar reconhecimento de operadoras e portais TISS.
- Criar grupos por especialidade médica.
- Permitir regras personalizadas por médico ou clínica.
- Criar modo de plantão, modo consultório e modo pesquisa.
- Preparar empacotamento para publicação na Chrome Web Store.

## Publicação Como Extensão Chrome

Sim, é possível transformar este projeto em uma extensão publicada no Chrome. Tecnicamente ele já é uma extensão Chrome Manifest V3. Para publicar, será necessário:

- revisar nome, descrição, ícones e screenshots;
- preparar política de privacidade;
- empacotar a pasta `extension/`;
- criar uma conta de desenvolvedor no Chrome Web Store Developer Dashboard;
- enviar para revisão seguindo as políticas atuais da Chrome Web Store.

## Licença

Este projeto mantém os avisos de licença aplicáveis no arquivo `LICENSE`.
