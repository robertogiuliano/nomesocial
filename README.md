# Oficina 2 — Uso do nome social na Atenção Primária à Saúde

**Versão 1.0** · **NUSC — Núcleo de Saúde Coletiva** · **Universidade Estadual de Feira de Santana (UEFS)**

Aplicação interativa educativa em arquivo HTML único e 100% offline, desenvolvida para apoiar atividades de formação, educação permanente e reflexão crítica sobre o reconhecimento da identidade de gênero, o direito ao uso do nome social e as práticas de acolhimento à população trans na Atenção Primária à Saúde (APS).

## Visão geral

A ferramenta transforma a discussão dos conteúdos em uma dinâmica participativa entre duas equipes com alternância automática de rodadas, revelação controlada pelo facilitador, explicações educativas e referências normativas e científicas verificadas em todos os desafios.

| Característica | Especificação (v1.0) |
| :--- | :--- |
| Formato de entrega | Arquivo único `oficina2_nome_social_aps.html` (HTML5, CSS3 e JavaScript puro) |
| Funcionamento offline | 100% autossuficiente (sem bibliotecas externas, sem internet e com logotipo oficial da UEFS incorporado) |
| Compatibilidade | Computadores, notebooks, tablets e projeção em sala de aula |
| Bancos de conteúdo | 22 itens em **Mito ou verdade** e 30 situações + 1 **Situação de desempate** em **Conduta certa ou errada** |
| Modalidades | **Sorteador** (aleatório sem reposição) e **Balões** (estouro animado e remoção definitiva) |
| Pontuação | 10 pontos por acerto, 0 ponto por erro (sem desconto) |
| Persistência | Salvamento automático em `localStorage` com recuperação de partida interrompida |

## Como executar

1. Baixe ou copie o arquivo `oficina2_nome_social_aps.html` para o computador, notebook ou tablet.
2. Abra o arquivo diretamente em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari), sem necessidade de instalação de programas ou conexão com a internet.
3. Para uso em projetor, recomenda-se abrir em tela cheia (`F11` no Windows/Linux ou `Control + Command + F` no macOS).

## Fluxo da oficina

A navegação segue sete etapas sequenciais, nas quais a escolha do conteúdo sempre precede a escolha da modalidade:

1. **Tela inicial:** identificação institucional (UEFS e NUSC), boas-vindas e recuperação automática caso exista uma partida salva em andamento.
2. **Escolha do conteúdo:** seleção entre **Mito ou verdade** ou **Conduta certa ou errada** (bancos independentes que nunca se misturam na mesma partida).
3. **Escolha da modalidade:** **Sorteador** ou **Balões**.
4. **Configuração da partida:** personalização do nome das duas equipes (padrão: *Equipe Azul* e *Equipe Rosa*) e definição da quantidade de desafios (todos os itens do banco ou quantidade específica, sem repetição).
5. **Execução das rodadas:** sorteio ou escolha de um balão, leitura coletiva do enunciado e discussão conduzida pelo facilitador.
6. **Revelação e pontuação:** o facilitador aciona **REVELAR RESPOSTA** (contagem regressiva `3, 2, 1` e destaque visual da resposta oficial, explicação educativa e referências) e registra em seguida **ACERTOU (+10 pontos)** ou **ERROU (0 ponto)** para atualizar o placar e liberar o próximo desafio.
7. **Encerramento:** exibição do placar final, acertos, erros, total de desafios apresentados, identificação da equipe vencedora (ou mensagem de empate) e acesso opcional à **Situação de Desempate (Caso Helena)** na categoria de condutas.

## Painel administrativo oculto (Facilitador)

Para intervenções durante a atividade sem interromper a dinâmica projetada, a aplicação inclui um painel administrativo discreto acessível pelo botão **Facilitador** no canto inferior direito do rodapé.

- **Senha padrão (v1.0):** `nusc2026` (pode ser alterada na aba *D. Equipes e Partida* do próprio painel e fica salva no navegador).
- **A. Placar:** ajuste manual de pontos (`+10`, `-10` ou valor específico) e histórico com horário de todas as alterações administrativas.
- **B. Rodadas:** função **Desfazer rodada** com reversão completa (devolve o desafio ao sorteio ou restaura o balão, reverte pontuação/estatísticas e retorna o contador e a equipe da rodada) e troca manual da equipe da vez.
- **C. Desafios:** consulta aos itens da categoria ativa por status (*Todos*, *Disponíveis*, *Utilizados* e *Recuperados*), com visualização de enunciado, resposta, explicação e referências.
- **D. Equipes e Partida:** renomeação das equipes ao vivo, ajuste da quantidade de desafios, alteração da senha administrativa, reinício completo da partida ou encerramento antecipado.

> Nota: a senha administrativa atua como proteção contra acesso casual durante a oficina local, não devendo ser utilizada para proteger dados sensíveis.

## Recursos de acessibilidade, áudio e efeitos visuais

- **Efeitos sonoros sintetizados offline:** gerados via Web Audio API (cliques de seleção, embaralhamento, estouro de balão, contagem regressiva, revelação, pontuação e encerramento), com botão **Som: Ativo / Mudo** no topo da tela.
- **Efeitos visuais e movimento reduzido:** partículas no estouro dos balões, anéis de contagem no suspense, destaque animado no placar e confetes no encerramento, respeitando automaticamente a preferência do sistema (`prefers-reduced-motion`) e o botão manual **Animações: Suaves / Movimento: Reduzido**.
- **Legibilidade em projeção:** tipografia responsiva, alto contraste e paleta inspirada na bandeira do orgulho trans (`#5BCEFA`, `#F5A9B8`, `#FFFFFF`, `#F9F7F6`, `#344D5B` e `#374151`).

## Manutenção e atualização dos conteúdos

Os bancos de desafios ficam isolados da lógica visual no objeto `CONTENT_BANK` no início do bloco `<script>` de `oficina2_nome_social_aps.html`, divididos em:

- `CONTENT_BANK.mitoVerdade` (`MV-01` a `MV-22`)
- `CONTENT_BANK.conduta` (`CD-01` a `CD-30`)
- `CONTENT_BANK.desempateConduta` (`CD-DESEMPATE`)

Para editar ou incluir novos itens, basta atualizar o objeto `CONTENT_BANK` preservando os campos `id`, `number`, `statement`, `answerCode`, `answerLabel`, `answerSubLabel`, `explanation`, `reference` e `referenceStatus`.

## Principais bases normativas e referências utilizadas

- Brasil. Constituição da República Federativa do Brasil de 1988 (arts. 1º, III e 196).
- Brasil. Lei nº 8.080, de 19 de setembro de 1990 (Lei Orgânica da Saúde).
- Brasil. Ministério da Saúde. Portaria GM/MS nº 1.820, de 13 de agosto de 2009 (Carta dos Direitos dos Usuários da Saúde).
- Brasil. Ministério da Saúde. Portaria GM/MS nº 2.836, de 1º de dezembro de 2011 (Política Nacional de Saúde Integral LGBT).
- Brasil. Ministério da Saúde. Portaria GM/MS nº 2.803, de 19 de novembro de 2013 (Processo Transexualizador no SUS).
- Brasil. Presidência da República. Decreto nº 8.727, de 28 de abril de 2016 (Uso do nome social e reconhecimento da identidade de gênero).
- Brasil. Ministério da Saúde. *Transexualidade e travestilidade na saúde*, 2015; Nota Técnica nº 9/2023-COSAH/CGACI/DGCI/SAPS/MS (câncer de próstata).
- Instituto Nacional de Câncer (INCA). *Detecção precoce do câncer de mama* (atualização de setembro de 2025).
- Secretaria Municipal da Saúde de São Paulo (SMS-SP). *Protocolo para o atendimento de pessoas transexuais e travestis no município de São Paulo*, 2020.
- Conselho Federal de Psicologia (CFP). Resoluções nº 01/1999 e nº 01/2018.
- World Professional Association for Transgender Health (WPATH). *Standards of Care for the Health of Transgender and Gender Diverse People, Version 8 (SOC-8)*, 2022.

## Histórico de versões

- **v1.0.0 (Dezembro de 2026):** lançamento inicial completo em HTML único offline com os dois bancos independentes (52 desafios regulares + 1 situação de desempate), modalidades Sorteador e Balões, revelação com suspense seguida de registro de pontuação, referências verificadas em todos os itens, painel administrativo oculto, persistência local e efeitos sonoros e visuais offline.

## Créditos institucionais

Desenvolvido para atividades de formação do **NUSC — Núcleo de Saúde Coletiva** da **Universidade Estadual de Feira de Santana (UEFS)**.
