# Documentação da API de integração multiclínica

Bem-vindo à documentação da API de integração da Multiclinica! Esta API permitir-lhe-á integrar os seus serviços no nosso sistema de cuidados clínicos online com a Multiclinica de uma forma simples e eficiente. Abaixo encontrará informação detalhada sobre como utilizar esta API para efectuar diversas operações.

## Requisitos do cliente de integração

Antes de poder começar a utilizar a API de integração, o seu cliente tem de cumprir os seguintes requisitos:

1. **Chave pública encriptada**: É necessário ter uma chave pública encriptada para garantir uma comunicação segura entre o seu cliente e o servidor de autenticação. Esta chave ser-lhe-á entregue directamente e recomenda-se que seja guardada num ambiente seguro.

> O formato da chave deve ter o seguinte formato:

> ```text
> -----BEGIN PUBLIC KEY-----[CONTEÚDO_DA_SUA_CHAVE_ENCRIPTADA]-----END PUBLIC KEY-----
> ```

2. **Identificador público do cliente**: Deve ter um identificador único associado à sua integração.

3. **Identificador clínico atribuído**: É necessário atribuir um identificador clínico específico ao seu cliente, que será utilizado para associar correctamente os dados e as acções realizadas na Multiclinica.

4. **Código do país**: É necessário um código de país válido que corresponda à localização de sua clínica ou sistema de atendimento.

> Os códigos de país suportados atualmente são:
> - ES
> - CL
> - BR
> - CO

## Autenticação

Para começar a usar a API de integração, você precisará se autenticar em nosso servidor de autorização do MIT Sessioner. A autenticação é feita usando um mecanismo baseado em token. Para obter um token de acesso válido, siga as etapas abaixo:

1. Prepare sua chave criptografada e os dados de integração descritos na seção de requisitos.
2. Faça uma solicitação HTTP POST para o ponto de entrada de autenticação fornecendo suas credenciais.
3. Se as credenciais estiverem corretas, você receberá um token de acesso válido na resposta.
4. Inclua esse token nos cabeçalhos de todas as suas solicitações à API da Multiclinic como `"Authorization: Bearer {youru_token}"`.

Referências:

- [Especificação de autenticação do MIT](https://github.com/AtrysGlobal/integrations-sdk/wiki/Get-Session-Token).


## MIT Rule Engine

Uma vez autenticado com sucesso, você terá acesso ao MIT Rule Engine, que lhe permitirá serializar os dados dos seus usuários para que eles possam ser registrados na Multiclinica. Por meio dessa ferramenta, você poderá "mapear" os dados dos seus pacientes e enviá-los para a nossa plataforma. Esses dados serão utilizados para agilizar o processo de registro e manter as informações de seus pacientes atualizadas na Multiclinica.

Referências:

- [Especificação do Rule Engine](https://github.com/AtrysGlobal/integrations-sdk/wiki/Serialize-User-Data).

## Configurações de cabeçalho HTTP

Para a comunicação com a API da Multiclínica, você deve especificar (além do cabeçalho de autorização) os seguintes cabeçalhos em cada solicitação HTTP para a API:

- **Setup:** Código de país atribuído (ES, BR, CL ou CO)
- **locale:** Código do idioma (es_ES, pt_BR, es_CL ou es_CO)
- **Atrys-Product:** Atribua o valor explícito "SDK".


Os exemplos podem ser encontrados nos arquivos de especificação.

## Obter tokens de sessão (login do paciente)

Uma vez autenticado, você poderá obter tokens de sessão para seus usuários registrados. Esses tokens serão necessários para executar ações em nome dos pacientes. Para obter um token de sessão, você precisará fazer uma solicitação HTTP POST para o ponto de entrada correspondente, fornecendo as informações necessárias, como o ID do usuário e o ID da clínica atribuída. 

Você receberá um token de sessão válido na resposta, que poderá ser incluído nas solicitações a serem feitas em nome do paciente.

Referências:

- [Especificação de login para pacientes de integração](https://github.com/AtrysGlobal/integrations-sdk/wiki/Integration-Patient-Login).


## Agendar e consolidar consultas

Com a API da Multiclinica, você poderá agendar e consolidar consultas de saúde em nome dos pacientes. Isso permitirá que você gerencie consultas e agende horários de atendimento com eficiência. Use os pontos de entrada apropriados para enviar detalhes da consulta, como ID do paciente, data e hora da consulta e qualquer outra informação relevante.


Referências:

- [Faça uma reserva para uma consulta imediata](https://github.com/AtrysGlobal/integrations-sdk/wiki/Reserve-Immediate-Appointment).
- [Consolidar uma consulta imediata](https://github.com/AtrysGlobal/integrations-sdk/wiki/Consolidate-Immediate-Appointment).

## Gerar links SSO

Por meio de nossa API, você poderá gerar links SSO (Single Sign-On) para que seus usuários possam acessar facilmente a Multiclinica sem a necessidade de se autenticar novamente. Esses links simplificam a experiência de login e permitem uma transição suave entre seu sistema e o Multiclinica.

Referências:

- [Especificação de geração de link de SSO](https://github.com/AtrysGlobal/integrations-sdk/wiki/Generate-SSO-Link).
