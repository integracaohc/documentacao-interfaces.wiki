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
```
select
nr_titulo,
nr_seq_baixa,
nr_sequencia
from tasy.hc_ih_130_3 where ie_situacao_integracao = :col1
```

3. Abaixo o sql necessário para preencher as informações dos itens da baixa: 
```
select h.cd_company,
h.dt_movimento,
h.vl_movimento,
h.nr_titulo_sap,
h.mes_contabil,
h.cd_conta_contabil,
h.cd_centro_custo,
h.entry_key,
h.ie_moeda,
h.ds_tipo_documento,
h.ie_tipo_titulo
h.ie_adiantamento, 
h.nr_cpf_cnpj
from tasy.HC_IH_130_3_V h where nr_titulo = :col1 and nr_seq_baixa_titulo = :col2 and nr_sequencia = :col3
```

4. Consulta para atualização de Status: 
```
update tasy.hc_ih_130_3
set ie_situacao_integracao = :col1, dt_integracao = sysdate
where NR_TITULO = :col2 and NR_SEQ_BAIXA = :col3 and NR_SEQUENCIA = :col4
```

5. Tabela hc_ih_130:

| Banco | Data type | Descrição |
| --- | --- | --- |
| NR_TITULO  | NUMBER(10,0)  | Numero da baixa de compra ou da ordem de compra, dependendo da IE_TIPO  |
| NR_SEQ_BAIXA  | NUMBER(10,0)  | Número sequência da baixa |
| NR_SEQUENCIA   | NUMBER(5,0)  | Número sequência que representa a quantidade de disparos de um mesmo dado  |
| DT_INTEGRACAO   | DATE   | Data em que foi enviado para o SAP  |
| IE_SITUACAO_INTEGRACAO   | VARCHAR2(1 BYTE)   | 1 = Aguardando envio; 2 = Efetuando envio; 3 = Envio efetuado; 9 = Erro no envio  |
| CD_TRANSACAO   | VARCHAR2(40 BYTE)   | Transação informada pela integração, após o envio  |
| NR_DOC_SAP   | VARCHAR2(40 BYTE)   |  |
 
# Baixa de adiantamento 

# Exemplos de payloads gerados para o Barramento

* Baixa de título:
```
"transactionId": "d9dc2ad2-4de9-4002-8b2a-4d8cd08d374d", 
        "Payload": { 
            "reference": "3227407", 
            "currency": "BRL", 
            "fiscalMonth": 2, 
            "documentDate": "2025-02-18", 
            "companyId": "1000", 
            "documentType": "HI", 
            "movementType": "PF", 
            "referenceDocumentNumber": "", 
            "documentHeaderText": "", 
            "totalValue": false, 
            "accountingDocument": 1800182317, 
            "clientCode": "99999999999", 
            "items": [ 
                { 
                    "entryKey": 40, 
                    "incomeAmount": 610.69, 
                    "deliveryDate": "2025-02-18", 
                    "assignment": "3227407/400902", 
                    "accountingAccount": "1110101007", 
                    "costCenter": "" 
                } 
            ] 
        }
```

* Baixa de adiantamento são necessários dois disparos:
1°
```
"transactionId": "58877269-0925-4033-a27a-ebfd5d719b6d", 
        "Payload": { 
            "reference": "376431", 
            "currency": "BRL", 
            "fiscalMonth": 2, 
            "documentDate": "2025-02-17", 
            "companyId": "2200", 
            "documentType": "HI", 
            "movementType": "PF", 
            "referenceDocumentNumber": "", 
            "documentHeaderText": "", 
            "totalValue": false, 
            "accountingDocument": 0, 
            "clientCode": "04951967979", 
            "items": [ 
               { 
                    "entryKey": 40, 
                    "incomeAmount": 1865, 
                    "deliveryDate": "2025-02-17", 
                    "assignment": "376431/137454", 
                    "accountingAccount": "1110201005", 
                    "costCenter": "" 
                } 
            ] 
        }
```

2°
```
"transactionId": "a6d58a5b-9928-4854-9c0f-1473b5d68bf3", 
        "Payload": { 
            "reference": "204905", 
            "currency": "BRL", 
            "fiscalMonth": 2, 
            "documentDate": "2025-02-17", 
            "companyId": "2200", 
            "documentType": "HI", 
            "movementType": "PF", 
            "referenceDocumentNumber": "", 
            "documentHeaderText": "", 
            "totalValue": false, 
            "accountingDocument": 1400053085, 
            "advanceType": "A", 
            "clientCode": "04951967979", 
            "items": [ 
                { 
                    "entryKey": 50, 
                    "incomeAmount": 1865, 
                    "deliveryDate": "2025-02-17", 
                    "assignment": "204905/137454", 
                    "accountingAccount": "1110201005", 
                    "costCenter": "" 
                } 
            ] 
        }
```

# Considerações 
Os campos devem ser exatamente como criados na view para que não ocorra falhas na integração. Qualquer necessidade de alteração deverá comunicar o DBA do sistema origem para correção; 

# Resultados esperados 
Adequação da integração usando o modelo da HC. 

# Ações corretivas 
Quaisquer divergências de valores devem ser levadas para correção quando identificadas. 


