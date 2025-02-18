A IH130 é uma interface para realizar as baixas de títulos enviadas pelo HIS para o SAP. A baixa de título significa transformar um título a pagar ou a receber em um título pago ou recebido, respectivamente. 

O Manual serve para descrever as etapas necessárias para a leitura, transformação e envio dos dados para uma API no Barramento, onde serão realizadas as transformações para integrar com o SAP. 

# Passos críticos 
Para obter os campos do banco de dados, é necessário solicitar ao DBA a criação das views dentro dos sistemas origem.  

Após criar a view, basta desenvolver a lógica para buscar as informações.  

* Ler os dados pendentes da view com um determinado status (ie_situacao_integracao = 1); 
* Alterar o status do registro para ‘Em processamento’ - (ie_situacao_integracao = 2); 
* Adequar os dados para o contrato da API; 
* Enviar para a API; 
* Com base no retorno da API, o status do registro é atualizado no banco conforme o SQL de update disponibilizado; 

Atualmente, a tecnologia   utilizada é em Golang. 

1. Legenda do ie_situacao_integracao:

* 1: aguardando envio; 
* 2: em processamento; 
* 3: enviado com sucesso; 
* 4: envio realizado, porém, API retornou status http que remete há alguma instabilidade; 
* 5: segunda tentativa de um registro em status = 4; 
* 6: dado incorreto ou que retornou erro de instabilidade após a segunda tentativa (status = 5) 


2. Consulta utilizada na IH130 para obter as baixas que serão lidas da view: 

`select
nr_titulo,
nr_seq_baixa,
nr_sequencia
from tasy.hc_ih_130_3 where ie_situacao_integracao = :col1 `

3. Abaixo o sql necessário para preencher as informações dos itens da baixa: 

> `select h.cd_company, `
`h.dt_movimento,`
`h.vl_movimento,`
`h.nr_titulo_sap,`
`h.mes_contabil,`
`h.cd_conta_contabil,`
`h.cd_centro_custo,`
`h.entry_key,`
`h.ie_moeda,`
`h.ds_tipo_documento,`
`h.ie_tipo_titulo`
`h.ie_adiantamento, `
`h.nr_cpf_cnpj`
`from tasy.HC_IH_130_3_V h where nr_titulo = :col1 and nr_seq_baixa_titulo = :col2 and nr_sequencia = :col3 `

 

 

    Consulta para atualização de Status: 

update tasy.hc_ih_130_3 

set ie_situacao_integracao = :col1, dt_integracao = sysdate 

where NR_TITULO = :col2 and NR_SEQ_BAIXA = :col3 and NR_SEQUENCIA = :col4 

 

 

    Tabela hc_ih_130: 
 