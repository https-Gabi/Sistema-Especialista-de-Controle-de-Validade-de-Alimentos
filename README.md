# Sistema-Especialista-de-Controle-de-Validade-de-Alimentos

# Escopo e Fontes — Sistema Especialista de Controle de Validade de Alimentos

## 1. Decisão Apoiada (em uma frase)
Apoiar o estoquista de uma mercearia fictícia na definição da destinação operacional diária de um lote de alimento embalado (manter na prateleira regular, mover para área de giro rápido/promoção, congelar para extensão de uso ou retirar para descarte/triagem), com base nos dias restantes até o vencimento, condição física da embalagem e tipo de armazenamento.

---

## 2. Detalhamento do Escopo

- **Usuário primário:** Operador(a) de estoque e reposição de prateleiras de uma mercearia de bairro fictícia (*Mercearia Boa Compra*).
- **Situação em que a decisão ocorre:** Durante a conferência diária matinal de rotina das gôndolas e da câmara fria, antes da abertura da loja ao público, ao avaliar lotes individuais de alimentos industrializados ou pré-embalados.
- **Fatos de entrada observáveis:**
  - `categoria_alimento`: tipo do produto (`seco_mercearia`, `laticinio_resfriado`, `carne_fresca`, `padaria_embalada`).
  - `dias_para_vencer`: número inteiro de dias restantes entre a data da conferência e a data de validade impressa no rótulo (valores negativos indicam produto já vencido).
  - `embalagem_integra`: estado visual do invólucro (`sim` ou `nao` — ex.: amassado profundo, rasgado, violado ou estufado).
  - `embalagem_estufada`: indicador específico de estufamento ou vazamento (`sim` ou `nao`).
  - `armazenamento_adequado`: se o item estava na temperatura/local indicado no rótulo no momento da conferência (`sim` ou `nao`).
  - `permite_congelamento`: indicação explícita na embalagem de que o produto pode ser congelado antes do vencimento (`sim` ou `nao`).
  - `dados_rotulo_legiveis`: se a data de validade e a identificação do lote estão legíveis (`sim` ou `nao`).

- **Saídas possíveis (conclusões do sistema):**
  1. `MANTER_EXPOSICAO_REGULAR`: produto dentro do prazo confortável e íntegro; permanece na gôndola padrão seguindo o fluxo PEPS (Primeiro que Entra, Primeiro que Sai). *(Encaminhamento favorável)*
  2. `MOVER_PARA_GIRO_RAPIDO`: produto próximo do vencimento, porém íntegro e seguro; deve ser deslocado para a seção de "Consumo Rápido / Oferta do Dia". *(Encaminhamento favorável)*
  3. `TRANSFERIR_PARA_CONGELAMENTO`: produto perecível no limite do prazo refrigerado, com autorização explícita do fabricante no rótulo para congelamento, podendo ser congelado pela equipe interna de cozinha/preparo. *(Encaminhamento favorável)*
  4. `DESCARTAR_IMEDIATAMENTE`: produto vencido, com embalagem estufada/violada ou armazenado fora da temperatura exigida; deve ser retirado de circulação e baixado no estoque. *(Encaminhamento negativo/bloqueio)*
  5. `ENCAMINHAR_ANALISE_HUMANA`: casos com rótulo ilegível, dados ausentes ou combinação atípica não prevista nas regras, exigindo inspeção presencial do encarregado de loja.

- **Limite explícito (o que o sistema NÃO decide e quando encaminha para análise humana):**
  - **O que não decide:** O sistema **não** realiza análise microbiológica, bromatológica ou clínica, **não** avalia alimentos preparados sem rótulo (hortifrúti a granel ou refeições prontas), **não** define preços ou percentuais de desconto e **não** substitui a inspeção sanitária oficial (ANVISA/Vigilância Sanitária).
  - **Quando encaminha para análise humana:** Sempre que `dados_rotulo_legiveis` for `nao`, quando houver qualquer fato obrigatório ausente/desconhecido (sem assumir ausência como fato negativo), ou quando o produto apresentar odor/cor atípicos relatados pelo operador mesmo dentro do prazo e com embalagem aparentemente íntegra.

---

## 3. Fontes Documentadas

### Fonte F01 — Procedimento Operacional Padrão (POP) Fictício de Controle de Estoque e Validade
- **Identificador:** `F01`
- **Título / Descrição:** POP-EST-04: Rotatividade PEPS, Prazos de Giro Rápido e Critérios de Retirada de Gôndola.
- **Autor / Órgão / Papel consultado:** Equipe de Operações e Logística Interna da *Mercearia Boa Compra* (documento normativo fictício elaborado pela dupla para delimitar os prazos internos da loja).
- **Versão / Data:** Versão 2.1 — Agosto de 2026.
- **Link ou local de acesso:** Repositório interno fictício do projeto (`docs/escopo_e_fontes.md`, Seção 3 — Fonte F01).
- **Trecho / Síntese usada:**
  - Produtos já vencidos (`dias_para_vencer < 0`) devem ser descartados imediatamente, independentemente da aparência da embalagem.
  - Produtos da categoria `seco_mercearia` com embalagem íntegra e mais de 15 dias para vencer permanecem na exposição regular; entre 1 e 15 dias para vencer devem ir para a área de giro rápido.
  - Produtos das categorias `laticinio_resfriado` e `padaria_embalada` com embalagem íntegra e mais de 5 dias para vencer permanecem na exposição regular; entre 1 e 5 dias para vencer devem ir para a área de giro rápido (caso não sejam direcionados ao congelamento).
  - Produtos da categoria `carne_fresca` resfriada com embalagem íntegra e mais de 3 dias para vencer permanecem na exposição regular; entre 1 e 3 dias para vencer devem ir para giro rápido ou congelamento, conforme indicação do rótulo.
  - Qualquer item com rótulo apagado, data ilegível ou informação incompleta sobre validade e condições de conservação não deve ser classificado automaticamente, devendo ser retido para verificação manual do encarregado da loja.
- **Limite conhecido:** O POP define apenas janelas operacionais internas de comercialização antes do vencimento; não contempla critérios técnicos de conservação térmica ou integridade física da embalagem, que dependem da Fonte F02.

### Fonte F02 — Guia Fictício de Boas Práticas de Conservação e Integridade de Embalagens
- **Identificador:** `F02`
- **Título / Descrição:** Manual Técnico Simplificado de Integridade de Embalagens e Cadeia de Frio no Varejo Alimentício.
- **Autor / Órgão / Papel consultado:** Coordenação Técnica de Qualidade Alimentar (síntese normativa fictícia elaborada pela dupla com base em práticas padrão de armazenamento de alimentos embalados).
- **Versão / Data:** Versão 1.0 — Setembro de 2026.
- **Link ou local de acesso:** Repositório interno fictício do projeto (`docs/escopo_e_fontes.md`, Seção 3 — Fonte F02).
- **Trecho / Síntese usada:**
  - Embalagens estufadas, com vazamento, perfuradas ou com lacre violado comprometem a barreira sanitária do alimento e exigem descarte imediato, mesmo que a data de validade ainda não tenha expirado.
  - Alimentos perecíveis (`laticinio_resfriado` e `carne_fresca`) encontrados fora da temperatura de refrigeração adequada (`armazenamento_adequado = nao`) devem ser descartados imediatamente devido à quebra da cadeia de frio.
  - Alimentos perecíveis próximos do vencimento (`dias_para_vencer` entre 0 e 3 dias para carnes ou entre 0 e 4 dias para laticínios/padaria), desde que com embalagem íntegra, armazenamento adequado e autorização explícita do fabricante no rótulo (`permite_congelamento = sim`), podem ser transferidos para congelamento interno antes de vencer.
  - Alimentos com `permite_congelamento = nao` ou sem essa informação no rótulo não podem ser congelados pela loja.
- **Limite conhecido:** Não estabelece prazos comerciais de exposição em prateleira nem regras de liquidação/giro rápido; aplica-se somente a produtos industrializados ou pré-embalados fechados (não cobre manipulação pós-abertura).

---

## 4. Diretrizes de Rastreabilidade e Tratamento de Incerteza
1. **Vínculo obrigatório:** Toda regra cadastrada em `src/base_conhecimento.py` e documentada em `docs/tabela_de_decisao.md` referencia explicitamente `F01`, `F02` ou ambas (`F01 + F02`).
2. **Ausência de dado não é fato negativo:** Se um fato de entrada vier como `None` / `"desconhecido"` (por exemplo, `permite_congelamento` não informado ou `dias_para_vencer` ausente), o motor de inferência **não** converte essa ausência em `"nao"` nem assume vencimento; o caso dispara a regra de dados insuficientes e resulta em `ENCAMINHAR_ANALISE_HUMANA`.
3. **Sem lacunas inventadas:** Nenhuma regra será criada fora dos critérios definidos nas sínteses de `F01` e `F02`.


# Tabela de Decisão — Sistema Especialista de Controle de Validade de Alimentos

## 1. Fatos de Entrada e Fatos Derivados

### Fatos de Entrada
- `dados_rotulo_legiveis`: booleano ou `None` (`True`, `False`, `None` se ausente/ilegível).
- `categoria_alimento`: string ou `None` (`"seco_mercearia"`, `"laticinio_resfriado"`, `"carne_fresca"`, `"padaria_embalada"`).
- `dias_para_vencer`: inteiro ou `None` (dias restantes até o vencimento; `< 0` indica vencido).
- `embalagem_integra`: booleano ou `None` (`True` = íntegra; `False` = avariada/violada/rasgada).
- `embalagem_estufada`: booleano ou `None` (`True` = estufada/vazando; `False` = sem estufamento/vazamento).
- `armazenamento_adequado`: booleano ou `None` (`True` = dentro do padrão exigido; `False` = fora da temperatura/condição adequada).
- `permite_congelamento`: booleano ou `None` (`True` = autorizado no rótulo; `False` = não autorizado no rótulo).
- `alerta_sensorial_manual`: booleano ou `None` (`True` = odor/cor/aspecto suspeito relatado; `False` = sem alteração sensorial relatada).

### Fatos Derivados (Encadeamento à Frente)
- `risco_critico_fisico_ou_prazo`: `"alto"` — derivado quando há vencimento, estufamento/vazamento ou quebra de armazenamento em perecível.
- `condicao_fisica_ok`: `True` — derivado quando rótulo é legível, não há alerta sensorial e embalagem e armazenamento estão adequados.
- `janela_prazo`: `"confortavel"`, `"giro_rapido"` ou `"vencido"` — derivado conforme a categoria e `dias_para_vencer`.

---

## 2. Política de Prioridade e Tratamento de Incerteza
1. **Incerteza / Dados ausentes (`ENCAMINHAR_ANALISE_HUMANA`):** ausência de informação obrigatória (`None`) ou rótulo ilegível nunca é tratada como fato negativo (`False`) nem como vencimento; encaminha para análise humana.
2. **Segurança / Risco crítico (`DESCARTAR_IMEDIATAMENTE`):** regras de descarte imediato (`R02`, `R03`, `R04`) têm prioridade sobre encaminhamentos favoráveis (`MANTER_EXPOSICAO_REGULAR`, `MOVER_PARA_GIRO_RAPIDO`, `TRANSFERIR_PARA_CONGELAMENTO`).
3. **Congelamento vs. Giro rápido:** quando um item perecível em janela curta atende aos critérios de congelamento seguro (`R11`, `R12`), `TRANSFERIR_PARA_CONGELAMENTO` tem prioridade sobre `MOVER_PARA_GIRO_RAPIDO` para evitar perda iminente de perecível.

---

## 3. Quadro de Regras (15 Regras Candidatas/Ativas)

| ID | Fonte | Condições (SE ...) | Fato Derivado / Conclusão (ENTÃO ...) | Tipo de Saída |
| :--- | :--- | :--- | :--- | :--- |
| **R01** | `F01` | `dados_rotulo_legiveis is None` ou `dados_rotulo_legiveis == False` ou `alerta_sensorial_manual is True` ou `dias_para_vencer is None` ou `categoria_alimento is None` | Conclusão: `ENCAMINHAR_ANALISE_HUMANA` | Encaminhamento humano |
| **R02** | `F01` | `dados_rotulo_legiveis == True` e `dias_para_vencer < 0` | Fato derivado: `janela_prazo = "vencido"`; Conclusão: `DESCARTAR_IMEDIATAMENTE` | Negativa / descarte |
| **R03** | `F02` | `dados_rotulo_legiveis == True` e `embalagem_estufada == True` | Fato derivado: `risco_critico_fisico_ou_prazo = "alto"`; Conclusão: `DESCARTAR_IMEDIATAMENTE` | Negativa / descarte |
| **R04** | `F02` | `dados_rotulo_legiveis == True` e `categoria_alimento in ["laticinio_resfriado", "carne_fresca"]` e `armazenamento_adequado == False` | Fato derivado: `risco_critico_fisico_ou_prazo = "alto"`; Conclusão: `DESCARTAR_IMEDIATAMENTE` | Negativa / descarte |
| **R05** | `F02` | `dados_rotulo_legiveis == True` e `embalagem_integra == False` e `embalagem_estufada == False` e `dias_para_vencer >= 0` | Conclusão: `ENCAMINHAR_ANALISE_HUMANA` | Encaminhamento humano |
| **R06** | `F01 + F02` | `dados_rotulo_legiveis == True` e `alerta_sensorial_manual is False` e `embalagem_integra == True` e `embalagem_estufada == False` e `armazenamento_adequado == True` e `dias_para_vencer >= 0` | Fato derivado: `condicao_fisica_ok = True` | Intermediária (fato) |
| **R07** | `F01` | `condicao_fisica_ok == True` e `categoria_alimento == "seco_mercearia"` e `dias_para_vencer > 15` | Fato derivado: `janela_prazo = "confortavel"`; Conclusão: `MANTER_EXPOSICAO_REGULAR` | Favorável / viável |
| **R08** | `F01` | `condicao_fisica_ok == True` e `categoria_alimento in ["laticinio_resfriado", "padaria_embalada"]` e `dias_para_vencer > 5` | Fato derivado: `janela_prazo = "confortavel"`; Conclusão: `MANTER_EXPOSICAO_REGULAR` | Favorável / viável |
| **R09** | `F01` | `condicao_fisica_ok == True` e `categoria_alimento == "carne_fresca"` e `dias_para_vencer > 3` | Fato derivado: `janela_prazo = "confortavel"`; Conclusão: `MANTER_EXPOSICAO_REGULAR` | Favorável / viável |
| **R10** | `F01` | `condicao_fisica_ok == True` e `categoria_alimento == "seco_mercearia"` e `0 <= dias_para_vencer <= 15` | Fato derivado: `janela_prazo = "giro_rapido"`; Conclusão: `MOVER_PARA_GIRO_RAPIDO` | Favorável / viável |
| **R11** | `F01 + F02` | `condicao_fisica_ok == True` e `categoria_alimento in ["laticinio_resfriado", "padaria_embalada"]` e `0 <= dias_para_vencer <= 4` e `permite_congelamento == True` | Conclusão: `TRANSFERIR_PARA_CONGELAMENTO` | Favorável / viável |
| **R12** | `F01 + F02` | `condicao_fisica_ok == True` e `categoria_alimento == "carne_fresca"` e `0 <= dias_para_vencer <= 3` e `permite_congelamento == True` | Conclusão: `TRANSFERIR_PARA_CONGELAMENTO` | Favorável / viável |
| **R13** | `F01` | `condicao_fisica_ok == True` e `categoria_alimento in ["laticinio_resfriado", "padaria_embalada"]` e `1 <= dias_para_vencer <= 5` e `permite_congelamento is not True` | Fato derivado: `janela_prazo = "giro_rapido"`; Conclusão: `MOVER_PARA_GIRO_RAPIDO` | Favorável / viável |
| **R14** | `F01` | `condicao_fisica_ok == True` e `categoria_alimento == "carne_fresca"` e `1 <= dias_para_vencer <= 3` e `permite_congelamento is not True` | Fato derivado: `janela_prazo = "giro_rapido"`; Conclusão: `MOVER_PARA_GIRO_RAPIDO` | Favorável / viável |
| **R15** | `F01 + F02` | `condicao_fisica_ok == True` e `categoria_alimento in ["laticinio_resfriado", "padaria_embalada", "carne_fresca"]` e `dias_para_vencer == 0` e `permite_congelamento is not True` | Conclusão: `ENCAMINHAR_ANALISE_HUMANA` | Encaminhamento humano |

---

## 4. Conferência dos Critérios do Passo 3
- **Quantidade de regras:** 15 regras (mínimo exigido: 12)[cite: 16].
- **Conclusões distintas:** 5 saídas (`MANTER_EXPOSICAO_REGULAR`, `MOVER_PARA_GIRO_RAPIDO`, `TRANSFERIR_PARA_CONGELAMENTO`, `DESCARTAR_IMEDIATAMENTE`, `ENCAMINHAR_ANALISE_HUMANA`) (mínimo exigido: 4)[cite: 16].
- **Regras com encaminhamento favorável ou viável:** 7 regras (`R07`, `R08`, `R09`, `R10`, `R11`, `R12`, `R13`, `R14` — 8 regras no total, bem acima do mínimo de 3)[cite: 16].
- **Ausência de redundância e tratamento de incompletude:** cada regra cobre uma faixa ou condição disjunta, e dados ausentes (`None`) vão para `ENCAMINHAR_ANALISE_HUMANA` em vez de virar descarte automático.
