# Sistema-Especialista-de-Controle-de-Validade-de-Alimentos

# Sistema Especialista de Controle de Validade de Alimentos

## 1. Título e Decisão Apoiada
**Título:** Sistema Especialista de Controle de Validade de Alimentos (*Mercearia Boa Compra*).  
**Decisão apoiada:** Apoiar o(a) estoquista na definição da destinação operacional diária de um lote de alimento embalado (manter na prateleira regular, mover para área de giro rápido, transferir para congelamento ou encaminhar para descarte/análise humana), com base nos dias restantes até o vencimento, condição da embalagem e armazenamento.

## 2. Escopo e Limites
- **Usuário primário:** Operador(a) de estoque e reposição de prateleiras (cenário fictício).
- **Situação:** Conferência matinal de rotina de lotes fechados e rotulados antes da abertura da loja.
- **Entradas:** `dados_rotulo_legiveis`, `categoria_alimento`, `dias_para_vencer`, `embalagem_integra`, `embalagem_estufada`, `armazenamento_adequado`, `permite_congelamento` e `alerta_sensorial_manual`.
- **Saídas possíveis:** `MANTER_EXPOSICAO_REGULAR`, `MOVER_PARA_GIRO_RAPIDO`, `TRANSFERIR_PARA_CONGELAMENTO`, `DESCARTAR_IMEDIATAMENTE` e `ENCAMINHAR_ANALISE_HUMANA`.
- **Limites:** Não realiza análise microbiológica ou clínica, não avalia produtos a granel sem rótulo, não define descontos e encaminha para análise humana sempre que houver rótulo ilegível, dado ausente (`None`) ou alerta sensorial.

## 3. Estrutura das Pastas
```text
A4_GonçalvesAndrade/
├── README.md
├── src/
│   ├── base_conhecimento.py
│   ├── inferencia.py
│   └── executar.py
├── tests/
│   └── test_sistema.py
└── docs/
    ├── escopo_e_fontes.md
    ├── tabela_de_decisao.md
    ├── matriz_regra-caso-fonte.md
    ├── declaracao_uso_ia.md
    └── transcricao_video.md
