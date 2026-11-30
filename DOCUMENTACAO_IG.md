# Sistema Integrado de Gestão – IG · Documentação Técnica

**Município:** Estância Turística de Paraguaçu Paulista · **Versão do sistema:** 1.0 (MVP web) · **Roteiro:** 2.0 (nuvem)
**Formulários oficiais incorporados:** Estudo Técnico Inicial **v7**, Plano de Trabalho **v8.3**, Avaliação Técnica de Planos de Trabalho **v1.3** e Lista de Verificação OSC/Entidade (substituem as versões anteriores).

---

## 1. Visão geral e como usar a versão 1.0

| Item | Descrição |
|---|---|
| Entrega | `sistema_ig_v1.html` – arquivo único (HTML5 + Tailwind CSS via CDN + JavaScript ES6), SPA reativa com menu por módulos |
| Execução | Abrir o arquivo no Chrome/Edge (duplo clique) ou publicar no GitHub Pages / servidor web interno |
| Persistência | `localStorage` do navegador (chave `ig.v1.mpp`); formulários externos em IndexedDB (`ig-forms`) |
| Brasão | Colocar `brasao_prefeitura.png` na mesma pasta do HTML. Alternativa: clicar no brasão do cabeçalho e enviar a imagem (fica guardada no navegador) |
| Formulários oficiais | ETI v7, Plano de Trabalho v8.3, Avaliação Técnica de Planos de Trabalho v1.3 e Lista de Verificação OSC/Entidade estão **embutidos no próprio HTML** (nenhum arquivo ao lado é necessário) |
| Dados | Todos os registros iniciais são **fictícios** (exemplos de Paraguaçu Paulista) |
| Internet | Necessária para as CDNs (Tailwind, Alpine.js do ETI, SheetJS para XLSX, fontes). **Recomendação à TI:** hospedar essas bibliotecas localmente para uso 100% offline |

### 1.1 Recursos transversais
- **CRUD completo** em todos os módulos: Novo, Editar, **Duplicar** (aproveita os dados do instrumento; zera repasses/execução e assinaturas), Excluir (somente Administrador).
- **Importação** CSV, JSON e XLSX com mapeamento de colunas por nome/prefixo do rótulo, pré-visualização e confirmação; modelo CSV por módulo.
- **Anexos em lote** (vários arquivos por vez) com hash SHA-256 e registro de data/hora.
- **Digitação por voz** (Web Speech API, pt-BR – Chrome/Edge) nos campos de texto.
- **Assinatura digital**: Sistema, GOV.BR (protocolo) ou Certificado ICP-Brasil (nº de série); grava hash SHA-256, signatário (CPF mascarado) e carimbo de tempo. Assinatura qualificada real → v2.0.
- **Impressão/visualização** e exportação **PDF** (impressão), **JSON, CSV e XLSX**.
- **Acessibilidade (e-MAG/WCAG)**: link “pular para o conteúdo”, foco visível, rótulos e `aria-*`, navegação por teclado, alto contraste, A−/A+.
- **LGPD**: mascaramento de dados pessoais, ciência registrada, trilha de auditoria, backup/restauração, Portal sem dados pessoais.
- **IA embarcada (v1.0)**: assistente local por regras (prazos, saldos, conformidade, busca, minutas). Sem envio de dados a terceiros.
- **Portal da Transparência**: espelho automático dos módulos (nenhuma digitação própria), em 6 visões; o perfil Cidadão enxerga somente o Portal.

### 1.2 Perfis e permissões (simulação de login)
| Perfil | Leitura | Escrita | Exclusão | Observações |
|---|---|---|---|---|
| Administrador | Tudo | Tudo | Sim | Único que edita Usuários e Estrutura; restaura dados de exemplo |
| Controle Interno | Tudo | Auditoria, Prestação de Contas (parcerias e convênios) | Não | Acesso à trilha de auditoria |
| Gestor/Fiscal | Tudo | Todos os módulos operacionais | Não | |
| Operador | Tudo (exceto Usuários no menu) | Módulos operacionais | Não | |
| Cidadão (Portal) | Somente Portal da Transparência | Não | Não | Dados pessoais omitidos |

> Na v1.0 o perfil é escolhido em uma lista (simulação). **Não é autenticação.** Autenticação real (gov.br/OIDC) é escopo da v2.0.

---

## 2. Arquitetura da versão 1.0

```
┌───────────────────────── Navegador (arquivo único) ─────────────────────────┐
│ UI (Tailwind) ── Roteador SPA ── Motor CRUD genérico (dicionário MODS)      │
│   │                 │                 │                                     │
│   │                 │                 ├─ Views especiais: Dashboard, BI, TC,│
│   │                 │                 │  Importação, Transparência, Audit.  │
│   │                 │                 └─ Formulários: ETI v7 / Plano v8.3   │
│   │                 │                    (iframe srcdoc, mesma origem)      │
│   └─ RBAC (5 perfis) └─ DB local ── localStorage (ig.v1.mpp) + IndexedDB    │
│  IA local por regras · Assinatura SHA-256 · Trilha de auditoria (_log)      │
└─────────────────────────────────────────────────────────────────────────────┘
        API Contábil/Financeira: SIMULADA na v1.0 (campos digitados/importados)
```

- **Motor schema-driven:** cada módulo é um objeto em `MODS` (`t` título, `f` campos, `cols` colunas da lista, `al` campos de prazo, `calc` regra de cálculo, `api` indica consumo da API Contábil na v2.0). Lista, formulário, impressão, importação, exportação e Portal são gerados a partir dele.
- **Tipos de campo:** `t` texto, `x` texto longo, `n` número, `m` moeda, `d` data, `s` lista, `r` referência a outro módulo, `sub` tabela interna (ex.: aditivos), `docs` anexos, `doc` CPF/CNPJ (validação de dígitos verificadores do CNPJ).
- **Alertas:** vermelho ≤ 15 dias ou vencido; amarelo ≤ 45; verde > 45 (prestação de contas, vigência, resposta a TCESP/CGU, licitações).
- **Registro padrão:** `id`, `criadoEm`, `atualizadoEm`, `docs[]`, `assinaturas[]` + campos do módulo.
- **Trilha de auditoria (`_log`):** `{t, u (perfil), acao, mod, id, desc}`; até 500 eventos; alimenta a linha do tempo do Dashboard.

### 2.1 Formulários incorporados (ETI v7, Plano v8.3, Avaliação v1.3, Lista de Verificação)
- O **ETI v7** já contém o **Plano v8.3** (idêntico ao arquivo avulso, MD5 `4063b178…`), instanciado duas vezes (10.1 Execução Direta e 10.2 Parceria/Ajuste). O IG embute o ETI completo e o Plano avulso (menu 4.4) em base64.
- Persistência própria: ETI `eti.rascunho.v1`, `eti.versoes.v1`, `eti.config.v1`; Plano `planoTrabalho.*` (rascunho, versões, modelos, docs). Não colidem com `ig.v1.mpp`.
- **Avaliação v1.3** (`avpt.config.v1`, `avpt.rascunho.v1`, `avpt.versoes.v1`) e **Lista de Verificação** (`chkosc.draft.v1`, `chkosc.versions.v1`, `chkosc.brasao.v1`, `chkosc.pdfv.v1`, `chkosc.layout.v1`) mantêm rascunhos próprios no localStorage; usam Tailwind, Alpine.js e pdf.js (a Lista também jsPDF e pdf-lib) via CDN.
- **Pontos de atenção** (ver análise de v7/v8.3): sem carimbo de versão no JSON do Plano; integração ETI→Plano por substituição de texto (frágil); cota de ~5 MB do localStorage; dependência de CDN; ausência de identificador comum (nº do processo) entre ETI, Plano e Termo – recomenda-se criá-lo na v2.0. **Tratamento de cada ponto na v2.0: ver §4.6.**

---

## 3. Especificação de dados

### 3.1 Estrutura organizacional (18 secretarias/órgãos)
PARAG-GAP Gabinete do Prefeito · PARAG-IMSS Instituto Municipal de Seguridade Social · PARAG-SMAA Agricultura e Abastecimento · PARAG-SMAF Administração e Finanças · PARAG-SMAJ Assuntos Jurídicos · PARAG-SMAS Assistência Social · PARAG-SMC Cultura · PARAG-SMDE Desenvolvimento Econômico · PARAG-SME Educação · PARAG-SMEL Esportes e Lazer · PARAG-SMMA Meio Ambiente e Projetos Especiais · PARAG-SMMUS Mobilidade Urbana e Segurança Pública · PARAG-SMOS Obras e Serviços Públicos · PARAG-SMPG Planejamento e Gestão Orçamentária · PARAG-SMRH Recursos Humanos · PARAG-SMS Saúde · PARAG-SMT Turismo · PARAG-SMUH Urbanismo e Habitação.

### 3.2 Relacionamentos principais
`osc` ← `termos` ← `exec_conv` / `pc_parcerias` · `fornecedores` ← `contratos` ← `exec_direta` · `licitacoes`/`dispensas`/`arp` → `contratos` · `emendas`/`ts_emendas` → `exec_emenda` · `conv_fed`/`conv_est` → `exec_conv` / `pc_convenios` · `dfd` → `pca` → `etp` → `pesquisa`/`riscos` → `tr`/`pb` → `licitacoes`.

### 3.3 Dicionário simplificado de campos (gerado a partir do código)

#### `usuarios` — Usuários e Perfis
_Menu: 1. Administração e Cadastros_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `nome` | Nome | texto | obrigatório |
| `email` | E-mail | texto |  |
| `perfil` | Perfil | lista | opções: Administrador / Controle Interno / Gestor/Fiscal / Operador / Cidadão (Portal) |
| `secretaria` | Secretaria | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `ativo` | Ativo | lista | opções: Sim / Não |

#### `fundos` — Fundos Municipais
_Menu: 1. Administração e Cadastros_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `nome` | Fundo | texto | obrigatório |
| `cnpj` | CNPJ | CPF/CNPJ |  |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `gestor` | Gestor do fundo | texto |  |

#### `autarquias` — Autarquias
_Menu: 1. Administração e Cadastros_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `nome` | Autarquia | texto | obrigatório |
| `sigla` | Sigla | texto |  |
| `cnpj` | CNPJ | CPF/CNPJ |  |
| `dirigente` | Dirigente | texto |  |

#### `servidores` — Servidores
_Menu: 1. Administração e Cadastros_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `nome` | Nome | texto | obrigatório |
| `cpf` | CPF | CPF/CNPJ | LGPD: mascarado |
| `matricula` | Matrícula | texto |  |
| `cargo` | Cargo | texto |  |
| `funcao` | Função | lista | opções: Ordenador de despesa / Controle Interno / Fiscal de contrato / Agente de contratação / Gestor de parceria / Outra |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `portaria` | Portaria/Decreto de designação | texto |  |

#### `fornecedores` — Fornecedores
_Menu: 1. Administração e Cadastros_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `nome` | Razão social | texto | obrigatório |
| `cnpj` | CNPJ | CPF/CNPJ | obrigatório |
| `porte` | Porte | lista | opções: MEI / ME / EPP / Médio / Grande |
| `cnae` | CNAE principal | texto |  |
| `email` | E-mail | texto |  |
| `telefone` | Telefone | texto |  |
| `situacao` | Situação | lista | opções: Regular / Irregular / Impedido (sanção) |

#### `osc` — Organizações da Sociedade Civil
_Menu: 1. Administração e Cadastros_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `nome` | Razão social | texto | obrigatório |
| `cnpj` | CNPJ | CPF/CNPJ | obrigatório |
| `area` | Área de atuação | lista | opções: Assistência Social / Saúde / Educação / Cultura / Esporte / Meio Ambiente / Outra |
| `presidente` | Dirigente/Presidente | texto |  |
| `email` | E-mail | texto |  |
| `telefone` | Telefone | texto |  |
| `endereco` | Endereço completo | texto |  |
| `conselho` | Inscrição em Conselho Municipal | texto |  |
| `crcValidade` | Validade do CRC/OSC | data |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ crcValidade (Certificado de regularidade (CRC/OSC))

#### `dfd` — DFD – Documento de Formalização de Demanda
_Menu: 2. Planejamento_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº DFD/Ano | texto | numeração automática |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `objeto` | Objeto da demanda | texto longo | obrigatório |
| `justificativa` | Justificativa da necessidade | texto longo |  |
| `quantidade` | Quantidade estimada | número |  |
| `valorEstimado` | Valor estimado (R$) | moeda (R$) |  |
| `anoPCA` | Ano do PCA | número |  |
| `prioridade` | Grau de prioridade | lista | opções: Alto / Médio / Baixo |
| `dataPretendida` | Data pretendida da contratação | data |  |
| `status` | Situação | lista | opções: Rascunho / Enviado / Aprovado / Consolidado no PCA |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `pca` — PCA – Plano de Contratações Anual
_Menu: 2. Planejamento_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `ano` | Ano | número | obrigatório |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `dfdRef` | DFD de origem | referência | → `dfd` |
| `descricao` | Descrição do item | texto longo | obrigatório |
| `modalidade` | Modalidade prevista | lista | opções: Pregão / Concorrência / Dispensa / Inexigibilidade / Credenciamento / Chamamento (parceria) |
| `valor` | Valor estimado (R$) | moeda (R$) |  |
| `trimestre` | Trimestre previsto | lista | opções: 1º / 2º / 3º / 4º |

#### `etp` — ETP – Estudo Técnico Preliminar
_Menu: 2. Planejamento_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº ETP/Ano | texto | numeração automática |
| `dfdRef` | DFD vinculado | referência | → `dfd` |
| `necessidade` | Descrição da necessidade | texto longo |  |
| `solucao` | Descrição da solução (art. 18 Lei 14.133) | texto longo |  |
| `requisitos` | Requisitos da contratação | texto longo |  |
| `mercado` | Levantamento de mercado | texto longo |  |
| `estimativa` | Estimativa do valor (R$) | moeda (R$) |  |
| `parcelamento` | Justificativa de (não) parcelamento | texto longo |  |
| `viabilidade` | Viabilidade | lista | opções: Viável / Inviável / Viável com ressalvas |
| `responsavel` | Responsável pela elaboração | texto |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `pesquisa` — Pesquisa de Preços
_Menu: 2. Planejamento_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº | texto | numeração automática |
| `objeto` | Objeto/Item | texto | obrigatório |
| `fonte` | Fonte | lista | opções: Painel de Preços / Atas de outros órgãos / Contratações similares / Cotação com fornecedores / Mídia especializada |
| `p1` | Preço 1 (R$) | moeda (R$) |  |
| `p2` | Preço 2 (R$) | moeda (R$) |  |
| `p3` | Preço 3 (R$) | moeda (R$) |  |
| `p4` | Preço 4 (R$) | moeda (R$) |  |
| `media` | Média (calc.) | moeda (R$) | somente leitura |
| `mediana` | Mediana (calc.) | moeda (R$) | somente leitura |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `riscos` — Matriz de Riscos
_Menu: 2. Planejamento_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `etpRef` | ETP vinculado | referência | → `etp` |
| `risco` | Risco identificado | texto longo | obrigatório |
| `probabilidade` | Probabilidade | lista | opções: Baixa / Média / Alta |
| `impacto` | Impacto | lista | opções: Baixo / Médio / Alto |
| `mitigacao` | Medida de mitigação | texto longo |  |
| `responsavel` | Responsável (parte) | lista | opções: Contratante / Contratada / Compartilhado |

#### `tr` — Termo de Referência
_Menu: 2. Planejamento_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº TR/Ano | texto | numeração automática |
| `etpRef` | ETP vinculado | referência | → `etp` |
| `objeto` | Objeto | texto longo | obrigatório |
| `fundamentacao` | Fundamentação da contratação | texto longo |  |
| `especificacao` | Especificação / requisitos | texto longo |  |
| `criterios` | Critérios de medição e pagamento | texto longo |  |
| `obrigacoes` | Obrigações das partes | texto longo |  |
| `prazo` | Prazo de execução/vigência | texto |  |
| `valorEstimado` | Valor estimado (R$) | moeda (R$) |  |
| `status` | Situação | lista | opções: Rascunho / Aprovado / Publicado |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `pb` — Projeto Básico
_Menu: 2. Planejamento_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº PB/Ano | texto | numeração automática |
| `objeto` | Objeto (obra/serviço de engenharia) | texto longo | obrigatório |
| `memorial` | Memorial descritivo | texto longo |  |
| `planilha` | Planilha orçamentária / SINAPI | texto longo |  |
| `bdi` | BDI (%) | número |  |
| `cronograma` | Cronograma físico-financeiro | texto longo |  |
| `art` | ART/RRT nº | texto |  |
| `valorEstimado` | Valor estimado (R$) | moeda (R$) |  |
| `status` | Situação | lista | opções: Rascunho / Aprovado / Publicado |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `licitacoes` — Processos Licitatórios _(API Contábil na v2.0)_
_Menu: 3. Licitações e Contratações_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº Processo/Ano | texto | numeração automática |
| `modalidade` | Modalidade | lista | opções: Pregão Eletrônico / Concorrência / Concurso / Leilão / Diálogo Competitivo |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `objeto` | Objeto | texto longo | obrigatório |
| `valor` | Valor estimado (R$) | moeda (R$) |  |
| `editalData` | Publicação do edital | data |  |
| `abertura` | Abertura das propostas | data |  |
| `prazoResposta` | Prazo de resposta ao TCESP/CGU (se houver) | data |  |
| `vencedor` | Vencedor | referência | → `fornecedores` |
| `homologacao` | Homologação | data |  |
| `procContabil` | Nº processo no Sistema Contábil (API) | texto |  |
| `status` | Situação | lista | opções: Planejamento / Edital publicado / Em julgamento / Homologado / Deserto/Fracassado / Revogado / Encerrado |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ abertura (Abertura das propostas); prazoResposta (Prazo de resposta (TCESP/CGU))

#### `dispensas` — Contratação Direta (Dispensa e Inexigibilidade) _(API Contábil na v2.0)_
_Menu: 3. Licitações e Contratações_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº/Ano | texto | numeração automática |
| `tipo` | Tipo | lista | opções: Dispensa / Inexigibilidade |
| `fundamento` | Fundamento legal | lista | opções: Art. 74 – Inexigibilidade / Art. 75, I – Obras/eng. até limite / Art. 75, II – Compras/serviços até limite / Art. 75, VIII – Emergência / Outro inciso do art. 75 |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `objeto` | Objeto | texto longo | obrigatório |
| `fornecedor` | Contratado | referência | → `fornecedores` |
| `valor` | Valor (R$) | moeda (R$) |  |
| `data` | Data da formalização | data |  |
| `justificativa` | Justificativa e razão da escolha | texto longo |  |
| `ratificacao` | Ratificação pela autoridade | data |  |
| `status` | Situação | lista | opções: Instruído / Ratificado / Publicado / Contratado |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `arp` — Atas de Registro de Preços
_Menu: 3. Licitações e Contratações_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº ARP/Ano | texto | numeração automática |
| `licitacao` | Licitação de origem | referência | → `licitacoes` |
| `objeto` | Objeto | texto longo | obrigatório |
| `fornecedor` | Fornecedor | referência | → `fornecedores` |
| `vUnit` | Valor unitário (R$) | moeda (R$) |  |
| `qtdTotal` | Quantidade registrada | número |  |
| `qtdUtilizada` | Quantidade utilizada | número |  |
| `qtdCarona` | Quantidade utilizada por caronas (órgãos não participantes) | número |  |
| `saldo` | Saldo (calc.) | número | somente leitura |
| `carona` | Saldo máx. p/ carona – limite 2× a qtd. registrada (calc.) | número | somente leitura |
| `validadeIni` | Início | data |  |
| `validadeFim` | Fim da vigência | data |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ validadeFim (Vigência da ARP)

#### `contratos` — Contratos, Aditivos e Apostilamentos _(API Contábil na v2.0)_
_Menu: 3. Licitações e Contratações_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº/Ano | texto | numeração automática |
| `tipo` | Instrumento | lista | opções: Contrato / Termo Aditivo / Apostilamento |
| `pai` | Contrato original (p/ aditivo/apostila) | referência | → `contratos` |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `objeto` | Objeto | texto longo | obrigatório |
| `fornecedor` | Contratado | referência | → `fornecedores` |
| `valor` | Valor (R$) | moeda (R$) |  |
| `vigenciaIni` | Vigência – início | data |  |
| `vigenciaFim` | Vigência – fim | data |  |
| `fiscal` | Fiscal do contrato | referência | → `servidores` |
| `gestor` | Gestor do contrato | referência | → `servidores` |
| `status` | Situação | lista | opções: Vigente / Suspenso / Encerrado / Rescindido |
| `justAdit` | Justificativa do aditivo/apostilamento | texto longo |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ vigenciaFim (Vigência do contrato)

#### `conv_fed` — Convênios Federais
_Menu: 4. Convênios e Transferências_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº do instrumento | texto | obrigatório |
| `plataforma` | Plataforma/Modalidade | lista | opções: Transferegov – Fundo a Fundo / Transferegov – Transferência Especial / Transferegov – Discricionária / Transferegov – Legal/Obrigatória / InvestSUS / SIMEC / Outra |
| `proposta` | Nº da proposta/processo | texto |  |
| `programa` | Programa/Ação orçamentária | texto |  |
| `concedente` | Órgão concedente (Ministério) | texto |  |
| `objeto` | Objeto | texto longo | obrigatório |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `vSolic` | Valor solicitado (R$) | moeda (R$) |  |
| `vAprov` | Valor aprovado (R$) | moeda (R$) |  |
| `vRepas` | Valor repassado (R$) | moeda (R$) |  |
| `vExec` | Valor executado (R$) | moeda (R$) |  |
| `contrapartida` | Contrapartida (R$) | moeda (R$) |  |
| `assinatura` | Data de assinatura | data |  |
| `vigIni` | Vigência – início | data |  |
| `vigFim` | Vigência – fim | data |  |
| `pcPrazo` | Prazo da prestação de contas | data |  |
| `conta` | Banco/Agência/Conta específica | texto |  |
| `status` | Situação | lista | opções: Proposta / Em análise / Cláusula suspensiva / Em execução / Prestação de contas / Concluído / Cancelado |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ vigFim (Vigência do convênio); pcPrazo (Prestação de contas)

#### `conv_est` — Convênios Estaduais (SP Demandas)
_Menu: 4. Convênios e Transferências_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº do convênio/demanda | texto | obrigatório |
| `tipo` | Tipo | lista | opções: Convênio / Auxílio/Subvenção / Indicação parlamentar estadual / Fundo a fundo estadual |
| `demanda` | Nº da demanda no SP Demandas | texto |  |
| `concedente` | Secretaria/Órgão estadual concedente | texto |  |
| `objeto` | Objeto | texto longo | obrigatório |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `vSolic` | Valor solicitado (R$) | moeda (R$) |  |
| `vAprov` | Valor aprovado (R$) | moeda (R$) |  |
| `vRepas` | Valor repassado (R$) | moeda (R$) |  |
| `vExec` | Valor executado (R$) | moeda (R$) |  |
| `contrapartida` | Contrapartida (R$) | moeda (R$) |  |
| `assinatura` | Data de assinatura | data |  |
| `vigIni` | Vigência – início | data |  |
| `vigFim` | Vigência – fim | data |  |
| `pcPrazo` | Prazo da prestação de contas | data |  |
| `conta` | Banco/Agência/Conta específica | texto |  |
| `status` | Situação | lista | opções: Cadastrada / Em análise / Aprovada / Em execução / Prestação de contas / Concluído / Cancelado |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ vigFim (Vigência do convênio); pcPrazo (Prestação de contas)

#### `emendas` — Emendas Parlamentares (execução direta)
_Menu: 4. Convênios e Transferências_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº/Ano da emenda | texto | obrigatório |
| `tipo` | Tipo de emenda | lista | opções: Municipal (impositiva) / Estadual / Federal individual / Federal de bancada / Transferência especial (Pix) |
| `autor` | Autor (parlamentar) | texto |  |
| `exercicio` | Exercício | número |  |
| `beneficiario` | Beneficiário | texto |  |
| `finalidade` | Finalidade | texto longo |  |
| `orgaoExec` | Órgão executor | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `despesa` | Tipo de despesa | lista | opções: Custeio / Investimento |
| `vSolic` | Valor solicitado (R$) | moeda (R$) |  |
| `vAprov` | Valor aprovado (R$) | moeda (R$) |  |
| `vRepas` | Valor repassado (R$) | moeda (R$) |  |
| `vExec` | Valor executado (R$) | moeda (R$) |  |
| `indicacao` | Data da indicação (TCESP) | data |  |
| `empenho` | Nº do empenho | texto |  |
| `pagamento` | Data do pagamento | data |  |
| `pcPrazo` | Prazo prestação/relatório | data |  |
| `status` | Situação | lista | opções: Indicada / Plano aprovado / Empenhada / Em execução / Paga / Prestação de contas / Concluída / Impedimento técnico |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ pcPrazo (Prazo de prestação/relatório de gestão)

#### `ts_emendas` — Emendas – Terceiro Setor
_Menu: 4.4 Parcerias Terceiro Setor_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº/Ano da emenda | texto | obrigatório |
| `esfera` | Esfera | lista | opções: Federal / Estadual / Municipal |
| `autor` | Autor | texto |  |
| `exercicio` | Exercício | número |  |
| `osc` | OSC beneficiária | referência | → `osc` |
| `finalidade` | Finalidade | texto longo |  |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `vSolic` | Valor solicitado (R$) | moeda (R$) |  |
| `vAprov` | Valor aprovado (R$) | moeda (R$) |  |
| `vRepas` | Valor repassado (R$) | moeda (R$) |  |
| `vExec` | Valor executado (R$) | moeda (R$) |  |
| `indicacao` | Data da indicação | data |  |
| `empenho` | Nº do empenho | texto |  |
| `pagamento` | Data do pagamento | data |  |
| `status` | Situação | lista | opções: Indicada / Plano de trabalho / Termo de fomento / Empenhada / Paga / Prestação de contas / Concluída |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `credenc` — Credenciamento (Edital e Certificado)
_Menu: 4.4 Parcerias Terceiro Setor_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Edital nº (Nº/Ano-SIGLA) | texto | obrigatório |
| `area` | Área da política | lista | opções: Saúde / Educação / Assistência Social |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `objeto` | Objeto | texto longo |  |
| `abertura` | Abertura | data |  |
| `validade` | Validade | data |  |
| `entidades` | Entidades credenciadas (certificados nº) | texto longo |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ validade (Validade do credenciamento)

#### `chamamento` — Chamamento Público (Edital)
_Menu: 4.4 Parcerias Terceiro Setor_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Edital nº (Nº/Ano-SIGLA) | texto | obrigatório |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `objeto` | Objeto | texto longo |  |
| `valor` | Valor de referência (R$) | moeda (R$) |  |
| `publicacao` | Publicação | data |  |
| `propostasAte` | Propostas até (mín. 30 dias) | data |  |
| `comissao` | Comissão de seleção (decreto) | texto |  |
| `resultado` | Resultado/homologação | data |  |
| `status` | Situação | lista | opções: Elaboração / Publicado / Julgamento / Recurso / Homologado / Deserto |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ propostasAte (Recebimento de propostas)

#### `justificativa` — Justificativa (sem chamamento / dispensa / inexigibilidade)
_Menu: 4.4 Parcerias Terceiro Setor_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº | texto | numeração automática |
| `tipo` | Tipo | lista | opções: Dispensa (art. 30) / Inexigibilidade (art. 31) / Sem chamamento – emenda (art. 29) |
| `osc` | OSC | referência | → `osc` |
| `objeto` | Objeto | texto longo |  |
| `valor` | Valor (R$) | moeda (R$) |  |
| `fundamento` | Fundamento legal / inciso | texto |  |
| `parecerJur` | Parecer jurídico (nº) | texto |  |
| `publicacao` | Publicação no Diário Oficial | data |  |
| `impugnacao` | Prazo de impugnação (5 dias) | data |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `termos` — Termos de Parceria e Convênios com OSC
_Menu: 4.4 Parcerias Terceiro Setor_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº do termo/Ano | texto | numeração automática |
| `tipo` | Tipo | lista | opções: Contrato de Gestão / Termo de Parceria / Termo de Colaboração / Termo de Fomento / Convênio |
| `osc` | OSC | referência | → `osc` |
| `secretaria` | Secretaria responsável | lista | opções: as 18 siglas PARAG-* (ver §3.1) |
| `objeto` | Objeto | texto longo | obrigatório |
| `fonte` | Fonte do recurso | lista | opções: Municipal / Estadual / Federal / Emenda municipal / Emenda estadual / Emenda federal |
| `vSolic` | Valor solicitado (R$) | moeda (R$) |  |
| `vAprov` | Valor aprovado (R$) | moeda (R$) |  |
| `vRepas` | Valor repassado (R$) | moeda (R$) |  |
| `vExec` | Valor executado (R$) | moeda (R$) |  |
| `vigIni` | Vigência – início | data |  |
| `vigFim` | Vigência – fim | data |  |
| `pcPrazo` | Próx. prestação de contas | data |  |
| `gestor` | Gestor da parceria | referência | → `servidores` |
| `status` | Situação | lista | opções: Em elaboração / Em análise / Aprovado / Em execução / Suspenso / Concluído / Cancelado |
| `aditivos` | Termos Aditivos / Apostilamentos | tabela interna | colunas: numero, tipo, data, novaVig, novoValor, just |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ vigFim (Vigência do termo); pcPrazo (Prestação de contas)

#### `exec_direta` — Execução Direta _(API Contábil na v2.0)_
_Menu: 5. Execução Orçamentária e Física_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº | texto | numeração automática |
| `tipo` | Documento | lista | opções: Ordem de Fornecimento / Ordem de Serviço / Medição / Recebimento Provisório / Recebimento Definitivo |
| `contrato` | Contrato/ARP | referência | → `contratos` |
| `descricao` | Descrição | texto longo |  |
| `valor` | Valor (R$) | moeda (R$) |  |
| `empenho` | Nº empenho (API contábil) | texto |  |
| `data` | Data | data |  |
| `fiscal` | Fiscal | referência | → `servidores` |
| `status` | Situação | lista | opções: Emitida / Em execução / Atestada / Paga / Glosada |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `exec_conv` — Execução de Convênios e Parcerias _(API Contábil na v2.0)_
_Menu: 5. Execução Orçamentária e Física_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `instrumento` | Instrumento (nº) | texto | obrigatório |
| `tipoInst` | Origem | lista | opções: Convênio federal / Convênio estadual / Termo OSC / Emenda |
| `parcela` | Parcela/Etapa | texto |  |
| `valorPrev` | Valor previsto (R$) | moeda (R$) |  |
| `valorRep` | Valor repassado (R$) | moeda (R$) |  |
| `dataPrev` | Data prevista | data |  |
| `dataRep` | Data efetiva do repasse | data |  |
| `meta` | Meta física | texto |  |
| `pctMeta` | % da meta executada | número |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `exec_emenda` — Rastreabilidade de Emendas (indicação → pagamento) _(API Contábil na v2.0)_
_Menu: 5. Execução Orçamentária e Física_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `emenda` | Emenda (nº) | texto | obrigatório |
| `indicacao` | Indicação | data |  |
| `plano` | Aprovação do plano | data |  |
| `empenhoNum` | Empenho nº | texto |  |
| `empenhoData` | Data do empenho | data |  |
| `liquidacao` | Liquidação | data |  |
| `pagamento` | Pagamento | data |  |
| `vPago` | Valor pago (R$) | moeda (R$) |  |
| `obs` | Observações | texto longo |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

#### `pc_parcerias` — Prestação de Contas – Parcerias (MROSC) _(API Contábil na v2.0)_
_Menu: 6. Prestação de Contas e Controle_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `termo` | Termo de parceria (nº) | texto | obrigatório |
| `periodo` | Tipo | lista | opções: Quadrimestral / Anual / Final |
| `prazo` | Prazo limite | data |  |
| `envio` | Data de envio pela OSC | data |  |
| `valor` | Valor prestado (R$) | moeda (R$) |  |
| `monitoramento` | Relatório de monitoramento e avaliação (CMA) | texto longo |  |
| `parecer` | Parecer conclusivo | lista | opções: Em análise / Aprovada / Aprovada com ressalvas / Rejeitada |
| `parecerTxt` | Fundamentação do parecer | texto longo |  |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ prazo (Prazo da prestação)

#### `pc_convenios` — Prestação de Contas – Convênios _(API Contábil na v2.0)_
_Menu: 6. Prestação de Contas e Controle_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `instrumento` | Convênio (nº) | texto | obrigatório |
| `plataforma` | Plataforma | lista | opções: Transferegov / SP Demandas / TCESP/AUDESP / Outra |
| `prazo` | Prazo limite | data |  |
| `envio` | Data de envio | data |  |
| `valor` | Valor prestado (R$) | moeda (R$) |  |
| `apontamentos` | Apontamentos/diligências | texto longo |  |
| `status` | Situação | lista | opções: A enviar / Enviada / Em análise / Aprovada / Reprovada / Tomada de contas especial |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ prazo (Prazo da prestação)

#### `auditoria` — Apontamentos do Controle Interno
_Menu: 6. Prestação de Contas e Controle_

| Campo (chave) | Rótulo | Tipo | Regras |
|---|---|---|---|
| `numero` | Nº | texto | numeração automática |
| `origem` | Origem | lista | opções: Controle Interno / TCESP / CGU / Ministério Público / Auditoria concedente |
| `referencia` | Instrumento/processo referenciado | texto |  |
| `descricao` | Apontamento | texto longo | obrigatório |
| `severidade` | Severidade | lista | opções: Baixa / Média / Alta / Crítica |
| `prazo` | Prazo de resposta | data |  |
| `resposta` | Resposta/justificativa | texto longo |  |
| `status` | Situação | lista | opções: Aberto / Respondido / Em saneamento / Encerrado |
| `docs` | Documentos anexos (inserção em lote) | anexos |  |

_Alertas de prazo:_ prazo (Prazo de resposta)


---

## 4. Plano de escalabilidade – Versão 2.0 (nuvem)

### 4.1 Objetivos
Multiusuário com autenticação real, dados centralizados e auditáveis, integração por API com o **Sistema Contábil e Financeiro**, envio a **Tribunais de Contas** nos leiautes oficiais, alta disponibilidade e conformidade com a **LGPD**.

### 4.2 Arquitetura-alvo (referência, agnóstica de fornecedor)
```
Cidadão / Servidores ──► CDN + WAF ──► Front-end SPA (React/Vue ou evolução do IG v1.0)
                                          │  HTTPS (OIDC / JWT)
                                          ▼
                                 API Gateway (rate-limit, RBAC)
        ┌───────────────┬───────────────┼────────────────┬────────────────┐
        ▼               ▼               ▼                ▼                ▼
  Serviço Cadastros  Planejamento/  Convênios, Emendas  Prestação de   Transparência
  e Segurança        Licitações     e Parcerias (MROSC) Contas/Auditoria (somente leitura)
        └───────┬───────┴───────┬───────┴────────┬───────┴────────┬───────┘
                ▼               ▼                ▼                ▼
        PostgreSQL (HA)   Object Storage    Fila/Eventos     Busca (OpenSearch)
        + auditoria       (anexos, PDFs)    (assíncrono)     + BI (data mart)
                                │
        Integrações: API Contábil/Financeira · AUDESP/TCESP · Transferegov · SP Demandas · gov.br (login e assinatura) · ICP-Brasil
```

### 4.3 Decisões técnicas
| Tema | Proposta |
|---|---|
| Banco de dados | PostgreSQL gerenciado, multi-AZ; esquema relacional derivado do dicionário (§3.3); tipos monetários `numeric(15,2)`; campos flexíveis em `jsonb` |
| Autenticação | OIDC com **gov.br** (cidadão/servidor) e perfis RBAC por secretaria; MFA para Administrador e Controle Interno |
| Assinatura | Integração com assinatura avançada/qualificada gov.br e ICP-Brasil (carimbo de tempo); hash do documento no banco |
| Anexos | Object storage com criptografia em repouso, antivírus e versionamento; hash SHA-256 registrado |
| API Contábil | Serviço de integração com contrato OpenAPI, execução idempotente, fila e reprocessamento; conciliação diária de empenho/liquidação/pagamento e repasses |
| Tribunais de Contas | Geradores de arquivos com validação por XSD/JSON Schema oficial (AUDESP), pré-validação e protocolo de envio; trilha de cada remessa |
| Transparência | Visão materializada somente leitura, publicada em domínio próprio; dados pessoais pseudonimizados; API aberta (CSV/JSON) |
| IA | LLM com RAG sobre a base e a legislação (Lei 14.133/2021, 13.019/2014, instruções do TCESP); sem treinar com dados pessoais; log de prompts e respostas; revisão humana obrigatória |
| Observabilidade | Logs estruturados, métricas, rastreamento, alertas; trilha de auditoria imutável (append-only) |
| Segurança | TLS 1.2+, WAF, segredos em cofre, backups diários com teste de restauração (RPO ≤ 24 h, RTO ≤ 4 h), hospedagem em território nacional |
| Entrega | Infraestrutura como código, CI/CD com testes automatizados, ambientes de homologação e produção |

### 4.4 Plano de migração por fases
| Fase | Escopo | Resultado |
|---|---|---|
| 0 – Preparação (1–2 meses) | Homologar a v1.0 com TI e Gestão; levantar leiautes oficiais e contrato da API Contábil; definir encarregado (DPO) | Backlog priorizado e termo de aceite |
| 1 – Fundação (2–3 meses) | Nuvem, banco, autenticação gov.br, RBAC, trilha de auditoria, migração do dicionário para esquema relacional | Cadastros e segurança em produção |
| 2 – Núcleo operacional (3–4 meses) | Planejamento, Licitações/Contratos, Convênios, Emendas, Terceiro Setor (com ETI e Plano nativos) | Substituição do localStorage; importação do que foi lançado na v1.0 (JSON de backup) |
| 3 – Integrações (2–3 meses) | API Contábil/Financeira, Transferegov, SP Demandas, AUDESP/TCESP | Execução e prestação de contas automatizadas |
| 4 – Transparência e BI (1–2 meses) | Portal público automático, data mart e painéis | Publicação e indicadores |
| 5 – IA e otimização (contínuo) | Assistente LLM/RAG, alertas preditivos, auditoria contínua | Ganhos de produtividade e controle |

### 4.5 Escalabilidade e custos
- **Carga prevista:** dezenas a centenas de usuários simultâneos e poucos milhares de instrumentos/ano – cabe em instância única de banco com réplica de leitura; serviços sem estado escalam horizontalmente.
- **Crescimento:** separar leitura (Portal/BI) da escrita, cache de consultas públicas na CDN, partição de tabelas de log por ano.
- **Migração de dados da v1.0:** exportar “Backup completo (JSON)” e carregar por rotina de importação validada (campo a campo), preservando `id`, datas, anexos e assinaturas.

### 4.6 Correções e criações previstas na v2.0 (pontos de atenção do ETI v7 / Plano v8.3)

| # | Ponto de atenção (v1.0) | Correção / criação na v2.0 | Critério de aceite |
|---|---|---|---|
| 1 | **Sem carimbo de versão** no JSON do Plano (só `formulario`, `nomeDocumento`, `geradoEm`, `campos`); ETI sem “v7” visível | **Envelope padrão versionado** para todo documento exportado/gravado: `{schema, schemaVersion, app:{nome,build}, geradoEm, hash, dados}`. Versão exibida no cabeçalho e no PDF/rodapé. **Migrações versionadas** (v7→2.x, v8.3→2.x, Avaliação v1.3, Lista) com adaptador para arquivos legados sem `schemaVersion` (a versão é inferida pelos campos, ex.: presença de `-base` e `-modo`) | Todo JSON antigo (v1.0) importa sem perda; teste automatizado por versão; versão visível em tela e PDF |
| 2 | **Integração ETI→Plano por substituição de texto** (frágil; falha silenciosa se uma função for renomeada) | **Plano e ETI como componentes nativos** com **contrato de API** (`PlanoService`: `totais()`, `importar()`, `validar()`, evento `plano.changed`), sem alterar código por texto. **Fonte única:** o mesmo componente Plano serve ao menu 4.4 e às seções 10.1/10.2 do ETI (modo `embed` por parâmetro) | Testes de contrato na CI; qualquer mudança de contrato quebra o build, não a tela |
| 3 | **Cota de ~5 MB do localStorage** (logo, anexos, rascunhos, versões) | Dados no **PostgreSQL**; anexos e logo em **object storage** (URL assinada, hash SHA-256); **rascunhos e versões no servidor** com autosave e controle de concorrência (bloqueio otimista). Cache offline opcional em IndexedDB com limite e aviso de espaço | Sem limite prático para o usuário; nenhum dado crítico depende do navegador |
| 4 | **Dependência de CDN** (Tailwind, Alpine.js, pdf.js, jsPDF, pdf-lib, SheetJS, fontes) | **Build próprio**: Tailwind compilado, bibliotecas e fontes empacotadas e servidas pelo domínio do Município, com **SRI** e **CSP estrita**. (Pode ser antecipado na v1.1: a TI hospeda as bibliotecas localmente) | Sistema íntegro com bloqueio total de CDNs externas |
| 5 | **Sem identificador comum** entre ETI, Plano e Termo | Entidade **`processo`** (UUID + nº do processo no SEI Cidades, com máscara e unicidade) e **`instrumento`** vinculados por chave estrangeira: **ETI → Plano → Chamamento/Justificativa → Termo → Execução → Prestação de Contas**. Todo documento carrega `processo_id`; linha do tempo única do processo; pré-preenchimento de OSC, secretaria e objeto a partir dos cadastros | Do Termo é possível abrir o ETI, o Plano, a Avaliação, a Lista e as prestações; relatório de “processos sem vínculo” zerado |

**Migração dos dados da v1.0 para o vínculo (item 5):** o backup JSON não traz o nº do processo; na carga inicial o sistema propõe o vínculo por correspondência (nº do termo, OSC e objeto) e o servidor confirma manualmente os casos ambíguos, registrando a decisão na trilha de auditoria.

**Alocação nas fases (§4.4):** itens 1 e 5 → Fase 1 (Fundação, modelo de dados e envelope); item 2 → Fase 2 (componentes nativos do Terceiro Setor); itens 3 e 4 → Fases 1–2 (infraestrutura e build); testes de contrato e de migração rodam a cada entrega.

---

## 5. Limitações conhecidas da v1.0 e lista de verificação para a TI
1. **Sem autenticação real**; perfis são simulados e os dados ficam no navegador de cada usuário (não há compartilhamento).
2. **API Contábil simulada**; leiaute AUDESP genérico (cabeçalho + registros) até a homologação do leiaute oficial.
3. **Dependência de CDN**; sem internet a interface perde o estilo. Hospedar Tailwind, Alpine.js e SheetJS localmente.
4. **Cota do localStorage (~5 MB):** anexos grandes não são guardados (>250 KB guardam apenas metadados/hash); fazer backup JSON periódico.
5. **Digitação por voz** depende do navegador (Chrome/Edge) e de conexão.
6. Antes de produção: revisão jurídica dos modelos (incisos do art. 30 da Lei 13.019/2014 no ETI), auditoria de acessibilidade e testes com usuários.
