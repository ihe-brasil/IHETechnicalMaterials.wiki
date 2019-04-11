#### Perfil Audit Trail and Node Authentication (ATNA)

Para a maioria das transações IHE existem mensagens de auditoria definidas. Por exemplo, para a transação ITI-18 "Registry Stored Query" são definidas duas mensagens de auditoria: uma relacionada com o envio da consulta pelo "Document Consumer" e outra relacionada com o recebimento da consulta pelo "Document Registry". Estas mensagem de auditoria são geradas e enviadas para o Audit Record Repository (ARR).

Ou seja, ainda pensando na transação ITI-18 "Registry Stored Query", se o seu sistema irá submeter uma consulta ele assume o papel do ator "Document Consumer". Neste caso, após submeter a consulta é necessário enviar uma mensagem "Document Consumer audit message" para o ARR. Por outro lado, ao processar a consulta, o "Document Registry" precisa enviar uma mensagem "Document Registry audit message" para o ARR. Veja o modelo de informação destas duas mensagens abaixo. 

Na pasta [ATNA example](https://github.com/ihe-brasil/IHETechnicalMaterials/tree/master/ATNA%20example) você encontrará [exemplos de mensagens de auditoria](https://github.com/ihe-brasil/IHETechnicalMaterials/tree/master/ATNA%20example/IHE%20Transactions%20Audit%20messages), o [XML Schema](https://github.com/ihe-brasil/IHETechnicalMaterials/tree/master/ATNA%20example/IHE%20Transactions%20Audit%20messages/dicom_ihe_ps3.15_a.5.1_2017c.xsd) e uma [prova de conceito](https://github.com/ihe-brasil/IHETechnicalMaterials/tree/master/ATNA%20example/Syslog%20POC) que utiliza o aplicativo [Packet Sender](https://packetsender.com/) para enviar mensagens de auditoria da transação ITI-41 para o simulador de Audit Record Repository (ARR) disponível no [Gazelle Security Suite](https://gazelle.ihe.net/gss/). 

Modelos de informação de mensagens de auditoria por Transação/Ator:

- Transãção XDS.b ITI-18 "Registry Stored Query"

  - Document Consumer audit message. Referência: [IHE ITI vol2a Section 3.18.5.1.1](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2a.pdf#page=128)
  - Document Registry audit message. Referência: [IHE ITI vol2a Section 3.18.5.1.2](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2a.pdf#page=130)

- Transãção XDS.b ITI-41 "Provide and Register Document Set-b"
    
  - Document Source audit Message. Referência: [IHE  ITI vol 2b Section 3.41.5.1.1](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=160) 
  - Document Repository audit message. Referência: [IHE ITI vol 2b Section 3.41.5.1.2](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=162) 
   
- Transação XDS.b ITI-42 "Register Document Set-b"

  - Document Repository audit message. Referência: [IHE ITI vol 2b Section 3.42.5.1.1](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=172)
  - Document Registry audit message. Referência: [IHE ITI vol 2b Section 3.42.5.1.2](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=173)

- Transãção XDS.b ITI-43 "Retrieve Document Set"

  - Document Consumer audit message. Referência: [IHE  ITI vol 2b Section 3.43.6.1.1](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=189) 
  - Document Repository audit message. Referência: [IHE ITI vol 2b Section 3.43.6.1.2](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=190) 

- Transação PIXv3 ITI-44 "Patient Identity Feed HL7 V3"

  - Patient Identity Source audit message. Referência: [IHE ITI vol 2b Section 3.44.5.1.1](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=214) 
  -  Patient Identifier Cross-reference Manager audit message. Referência: [IHE ITI vol 2b Section 3.44.5.1.2](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=215)
 
- Transação PIXv3 ITI-45 "PIXV3 Query"

  - Patient Identifier Cross-reference Consumer audit message. Referência: [IHE ITI vol 2b Section 3.45.5.1.1](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=231) 
  -  Patient Identifier Cross-reference Manager audit message. Referência: [IHE ITI vol 2b Section 3.45.5.1.2](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=233)

- Transação PDQv3 ITI-47 "Patient Demographics Query" HL7 V3

  - Patient Demographics Consumer audit message. Referência: [IHE ITI vol 2b Section 3.45.5.1.1](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=268) 
  -   Patient Demographics Supplier audit message. Referência: [IHE ITI vol 2b Section 3.45.5.1.2](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2b.pdf#page=270)
 

Referências:

- [IHE ITI Vol 1](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol1.pdf#page=68) - Audit Trail and Node Authentication (ATNA) Profile
- [IHE ITI Vol2a ITI-19](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2a.pdf#page=121) - Authenticate Node
- [IHE ITI Vol2a ITI-20](https://www.ihe.net/uploadedFiles/Documents/ITI/IHE_ITI_TF_Vol2a.pdf#page=138) - Record Audit Event