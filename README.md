# Convenção de Nomenclatura das Tabelas

## 1. Objetivo

Este documento estabelece o padrão de nomenclatura utilizado nas tabelas do banco de dados da **Intranet IASEP**.

A utilização de prefixos tem como objetivo identificar o **domínio funcional ou a responsabilidade da tabela**, facilitando a organização, manutenção e compreensão da estrutura do banco de dados.

Os prefixos devem representar conceitos estáveis do sistema e não setores ou unidades administrativas responsáveis pela operação das funcionalidades. Dessa forma, alterações na estrutura organizacional do órgão não implicam necessariamente alterações na nomenclatura das tabelas.

---

## 2. Padrão geral

As tabelas devem seguir, sempre que aplicável, o seguinte padrão:

`<prefixo>_<nome_da_entidade>`

Exemplos:

`seg_usuario`

`srv_servidor`

`ref_tipo_vinculo`

`org_lotacao`

`ff_folha_frequencia`

`doc_srv_portaria`

`cfg_configuracao_parametro`

O prefixo identifica o domínio ao qual a tabela pertence, enquanto o restante do nome identifica a entidade ou informação armazenada.

---

## 3. Prefixos adotados

| Prefixo | Domínio             | Responsabilidade                                                        |
| ------- | ------------------- | ----------------------------------------------------------------------- |
| `seg_`  | Segurança           | Autenticação, usuários, perfis, permissões e controle de acesso         |
| `srv_`  | Servidor            | Dados e registros relacionados à vida funcional do servidor             |
| `ref_`  | Referência          | Dados oficiais e tabelas de referência utilizadas pelos demais domínios |
| `org_`  | Organização         | Estrutura organizacional do órgão                                       |
| `ff_`   | Folha de Frequência | Informações e processos relacionados à frequência dos servidores        |
| `doc_`  | Documentos          | Documentos, arquivos, anexos e respectivos metadados                    |
| `h_`    | Histórico           | Histórico de alterações das informações persistidas                     |
| `imp_`  | Importação          | Processos e registros relacionados à importação de dados                |
| `cfg_`  | Configuração        | Parâmetros e configurações gerais da aplicação                          |

---

## 4. Segurança — `seg_`

O prefixo `seg_` identifica tabelas responsáveis pelos mecanismos de segurança, autenticação, autorização e controle de acesso da aplicação.

Exemplos:

`seg_usuario`

`seg_perfil`

`seg_funcionalidade`

`seg_perfil_funcionalidade`

As tabelas desse domínio não devem representar os dados funcionais do servidor, ainda que determinado usuário da aplicação esteja associado a um servidor.

---

## 5. Servidor — `srv_`

O prefixo `srv_` identifica informações diretamente relacionadas ao servidor e aos registros que compõem sua vida funcional.

Exemplos:

`srv_servidor`

`srv_endereco`

`srv_cargo`

`srv_funcao`

`srv_lotacao`

`srv_jornada`

`srv_afastamento`

`srv_comissao`

`srv_licenca`

`srv_portaria`

`srv_formacao_academica`

`srv_formacao_complementar`

Uma tabela `srv_` normalmente representa uma informação pertencente ou atribuída a um servidor específico.

Por exemplo, uma tabela de referência pode definir quais cargos existem oficialmente, enquanto `srv_cargo` registra o cargo atribuído a determinado servidor.

---

## 6. Referência — `ref_`

O prefixo `ref_` identifica tabelas que armazenam **dados oficiais ou referenciais** utilizados para composição e validação de registros de outros domínios.

Essas tabelas funcionam como catálogos de valores válidos para o sistema.

Exemplos:

`ref_tipo_vinculo`

`ref_regime_juridico`

`ref_tipo_afastamento`

`ref_tipo_comissao`

`ref_tipo_licenca`

`ref_tipo_portaria`

`ref_tipo_servidor`

A principal diferença entre `ref_` e `srv_` pode ser representada da seguinte forma:

`ref_` define **quais opções ou conceitos existem oficialmente**.

`srv_` registra **qual dessas informações está associada a determinado servidor**.

Exemplo conceitual:

`ref_tipo_afastamento → srv_afastamento → srv_servidor`

O domínio `ref_` não deve ser utilizado como agrupamento genérico para qualquer tabela pequena ou auxiliar. Seu uso deve estar restrito a informações referenciais compartilhadas pelos demais domínios.

---

## 7. Estrutura Organizacional — `org_`

O prefixo `org_` representa a estrutura organizacional do órgão.

Exemplos:

`org_diretoria`

`org_lotacao`

A separação entre estrutura organizacional e registros funcionais deve ser preservada.

Por exemplo:

`org_lotacao`

representa uma lotação existente na estrutura organizacional do IASEP.

Enquanto:

`srv_lotacao`

representa o vínculo ou histórico de lotação de determinado servidor.

Conceitualmente:

`org_lotacao → srv_lotacao → srv_servidor`

Dessa forma, alterações na vida funcional de um servidor não alteram a definição da unidade organizacional.

---

## 8. Folha de Frequência — `ff_`

O prefixo `ff_` identifica tabelas pertencentes ao módulo de Folha de Frequência.

Exemplos:

`ff_folha_frequencia`

`ff_registro_frequencia`

`ff_calendario`

As tabelas desse domínio armazenam informações necessárias à geração, gerenciamento e acompanhamento da frequência dos servidores.

O prefixo representa a funcionalidade do sistema independentemente do setor administrativo responsável por sua operação.

---

## 9. Documentos — `doc_`

O prefixo `doc_` identifica tabelas responsáveis pelo armazenamento das informações relacionadas a documentos e arquivos vinculados às entidades do sistema.

Exemplos:

`doc_srv_afastamento`

`doc_srv_comissao`

`doc_srv_licenca`

`doc_srv_portaria`

`doc_srv_formacao_academica`

O prefixo `doc_` deve ser utilizado em preferência a nomenclaturas baseadas na operação técnica realizada sobre o arquivo, como `upload_`.

Um documento permanece sendo um documento independentemente de ter sido recebido por upload, importação, integração externa ou gerado pela própria aplicação.

Quando o documento estiver associado a um registro do servidor, a nomenclatura poderá refletir essa relação.

Exemplo:

`srv_portaria → doc_srv_portaria`

---

## 10. Histórico — `h_`

O prefixo `h_` identifica tabelas destinadas à manutenção do histórico de alterações dos dados.

Sempre que possível, a tabela histórica deve preservar o nome da tabela original, adicionando `h_` como prefixo.

Exemplos:

`srv_servidor → h_srv_servidor`

`srv_cargo → h_srv_cargo`

`ref_tipo_vinculo → h_ref_tipo_vinculo`

`org_lotacao → h_org_lotacao`

`ff_folha_frequencia → h_ff_folha_frequencia`

`doc_srv_portaria → h_doc_srv_portaria`

`cfg_configuracao_parametro → h_cfg_configuracao_parametro`

O histórico técnico de alterações não deve ser confundido com o histórico funcional do servidor.

Por exemplo, os diferentes períodos em que um servidor esteve lotado em unidades distintas pertencem ao domínio funcional e devem ser representados em `srv_lotacao`.

A tabela `h_srv_lotacao`, por outro lado, representa o histórico das alterações realizadas sobre os registros de `srv_lotacao`.

---

## 11. Importação — `imp_`

O prefixo `imp_` identifica tabelas utilizadas nos processos de importação de informações para a Intranet.

Exemplos incluem importações provenientes de planilhas, sistemas legados ou outras fontes de dados.

As tabelas desse domínio podem armazenar dados temporários, informações de processamento, resultados de importações ou registros necessários para rastrear uma operação de importação.

Exemplo:

`imp_servidor_excel`

O domínio de importação não deve substituir o domínio definitivo da informação. Após validado e processado, o dado deve ser persistido na tabela correspondente ao seu domínio funcional.

---

## 12. Configuração — `cfg_`

O prefixo `cfg_` identifica tabelas destinadas ao armazenamento de parâmetros e configurações da aplicação.

Exemplos:

`cfg_configuracao_parametro`

`cfg_valor_parametro`

Esse domínio deve ser utilizado para configurações gerais do sistema que não pertençam exclusivamente a outro domínio funcional.

Caso uma configuração seja intrinsecamente específica de determinado módulo, deverá ser avaliada a possibilidade de mantê-la dentro do próprio domínio correspondente.

---

## 13. Relacionamento entre os domínios

Os prefixos não representam apenas agrupamentos visuais. Eles identificam diferentes responsabilidades dentro da arquitetura do sistema.

Um fluxo típico pode ser representado por:

`ref_tipo_afastamento → srv_afastamento → doc_srv_afastamento`

Onde:

* `ref_tipo_afastamento` define os tipos de afastamento reconhecidos pelo sistema;
* `srv_afastamento` registra um afastamento ocorrido na vida funcional de determinado servidor;
* `doc_srv_afastamento` armazena o documento relacionado ao afastamento.

Caso essas informações possuam controle histórico:

`h_ref_tipo_afastamento`

`h_srv_afastamento`

`h_doc_srv_afastamento`

Outro exemplo é a lotação:

`org_lotacao → srv_lotacao → srv_servidor`

Onde `org_lotacao` representa uma unidade existente na estrutura organizacional e `srv_lotacao` representa a passagem ou permanência de um servidor naquela unidade.

---

## 14. Regras de nomenclatura

Para manter a consistência da modelagem, devem ser observadas as seguintes regras:

1. Os nomes das tabelas devem utilizar letras minúsculas.

2. As palavras devem ser separadas utilizando `snake_case`.

3. Toda tabela pertencente a um domínio definido deve utilizar seu respectivo prefixo.

4. O prefixo deve representar a responsabilidade funcional da tabela, e não o setor administrativo responsável por utilizá-la.

5. Deve-se evitar prefixos técnicos que não agreguem significado funcional, como `tbl_`, `tb_` ou similares.

6. Deve-se evitar utilizar operações como prefixo de entidade, como `upload_`, quando a tabela representa efetivamente um documento.

7. Abreviações devem ser utilizadas apenas quando fizerem parte da convenção estabelecida ou forem amplamente compreendidas no contexto do projeto.

8. Tabelas históricas devem, sempre que possível, utilizar `h_` seguido do nome integral da tabela de origem.

9. Novos prefixos somente devem ser introduzidos quando houver um novo domínio funcional claramente definido.

10. A nomenclatura deve priorizar conceitos estáveis do negócio, evitando dependência dos nomes atuais dos setores administrativos.

---

## 15. Princípio geral

A nomenclatura do banco de dados deve representar **o que a informação significa dentro do sistema**, e não **quem atualmente é responsável por administrá-la**.

Assim, uma eventual alteração na estrutura administrativa do órgão não deve exigir alterações desnecessárias na estrutura do banco de dados.

A convenção adotada permite que os nomes das tabelas permaneçam semanticamente estáveis e, ao mesmo tempo, facilita a identificação dos diferentes domínios que compõem a Intranet IASEP.
