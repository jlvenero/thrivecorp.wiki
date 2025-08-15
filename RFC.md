# resumo

No cenário atual, empresas têm enfrentado o desafio de promover o bem-estar dos colaboradores de forma acessível e sustentável. O aumento de casos de estresse, sedentarismo e outras questões de saúde impacta diretamente a produtividade e o clima organizacional. Nesse contexto, surgem oportunidades para soluções digitais que incentivem hábitos saudáveis e fortaleçam a cultura organizacional. Atendendo a essa demanda, este documento propõe o desenvolvimento de uma plataforma de benefícios empresariais voltado à saúde, conectando empresas e academias por meio de um SaaS escalável e seguro, com foco em acessibilidade, gestão centralizada e incentivo à qualidade de vida no ambiente corporativo.

# Introdução

No atual cenário corporativo, a preocupação com o bem-estar dos colaboradores tornou-se um diferencial estratégico para as empresas. O aumento do estresse no trabalho, apontado pela OMS como uma das principais causas de absenteísmo e baixa produtividade, reforça a necessidade de soluções que promovam hábitos saudáveis de forma acessível. Diante desse desafio, este projeto propõe o desenvolvimento de um sistema de benefícios empresariais voltado à saúde, utilizando a arquitetura SaaS para garantir escalabilidade e segurança. A proposta inclui funcionalidades como o cadastro e gerenciamento de academias parceiras, a criação de planos de benefícios personalizados pelas empresas e o controle de acesso a serviços pelos colaboradores. Além de facilitar a conexão entre empresas e academias, a plataforma busca melhorar a qualidade de vida dos funcionários, reduzir custos com saúde corporativa e fortalecer a cultura organizacional.

# Descrição do projeto

Este trabalho apresenta o desenvolvimento de uma plataforma digital no modelo SaaS, voltada à gestão de benefícios corporativos relacionados à saúde e bem-estar dos colaboradores. A solução busca conectar empresas e academias em um ambiente virtual intuitivo e seguro, permitindo que o administrador da empresa gerencie os benefícios oferecidos aos colaboradores, com foco na saúde física e qualidade de vida. A plataforma visa facilitar o relacionamento entre empresas e academias, viabilizando o acesso a serviços com condições vantajosas.
Diferentemente de soluções semelhantes, o sistema propõe maior acessibilidade e flexibilidade para empresas de pequeno e médio porte, possibilitando a implementação de programas de saúde corporativa de maneira simples, escalável e com custos reduzidos. A proposta busca atender uma demanda crescente por soluções que promovam o bem-estar no ambiente de trabalho, sem comprometer a viabilidade operacional das empresas.

## Escopo do projeto (funcionalidades incluídas na versão inicial):
* Cadastro de empresas e academias.
* Gerenciamento de benefícios por parte das empresas.
* Visualização e controle de parcerias com academias.
* Controle básico de acesso por administradores.
* Colaboradores devem poder visualizar em quais academias têm acessos.


## Funcionalidades fora do escopo inicial:
* Gestão financeira ou contábil das empresas.
* Relatórios gerenciais avançados.
* Análise de desempenho dos colaboradores.
* Acesso avançado dos colaboradores à plataforma (previsto para versões futuras).
* Personalização avançada de planos de benefícios.


## Futuramente, está prevista a expansão das funcionalidades, incluindo:
* Permissão de acesso para que os colaboradores interajam com os benefícios disponíveis.
* Personalização de planos de benefícios conforme o perfil dos colaboradores.
* Inclusão de novas categorias de prestadores de serviços além de academias

# Especificação Técnica 
## Requisitos Funcionais (RF)
* RF1 - Fazer Login
> O prestador de serviço deve conseguir se cadastrar na plataforma.
* RF2 - Cadastrar academias
> O prestador, depois de logado deve conseguir cadastrar serviços de academias.
* RF3 - Gerenciar Serviços e Planos
> O prestador deve poder cadastrar, editar e remover planos de bem-estar oferecidos.
* RF4 - Gerenciar Inscrições de Colaboradores
> O prestador deve poder visualizar a lista de colaboradores que adquiriram seus planos de bem-estar.
* RF5 - Cadastrar endereço de academia
> Quando o prestador cadastrar a academia, inserindo os endereços, ela deve ser apresentada na tela de academias
* RF6 - Cadastrar CNPJ e Filiais
> O prestador pode cadastrar mais de uma academia na plataforma.
*RF7 - Cadastrar endereço de filiais						
> Unidades que compartilham o mesmo CNPJ, devem ter o endereço distintos.
* RF8 - Excluir academia
> O prestador pode deletar a academia do sistema.
* RF9 – Visualizar extrato de acessos de colaboradores 				    
> O prestador de serviço deve conseguir acessar uma tela com o registro dos  acessos de colaboradores às academias cadastradas.
* RF10 - Registrar seu usuário
> O administrador da empresa deve conseguir se registrar.
* RF11 - Trocar de senha
> Após o administrador da empresa acessar a plataforma, ele deve poder trocar as credenciais.
* RF12 - Registrar Empresa
> Após o login, o administrador deve poder registrar sua empresa na plataforma.
* RF13 - Cadastrar Colaboradores
> O administrador deve cadastrar seus colaboradores dentro da plataforma.
* RF14 - Excluir Empresa
> O administrador deve excluir a empresa da plataforma após confirmar a ação. 
* RF15 - Desativar colaborador							  
> Todos os colaboradores associados devem ser desativados ao excluir a empresa.
* RF16 - Baixar Relatório de Colaboradores
> O administrador deve conseguir gerar um relatório com a lista de colaboradores ativos utilizando determinada academia.
* RF17 – Gerar extrato mensal consolidado de utilização				    
> O administrador deve conseguir gerar um extrato detalhado com a quantidade de acessos dos colaboradores às academias.
* RF18 - Colaborador deve conseguir logar						    
> O sistema deve permitir que o colaborador acesse sua conta utilizando suas credenciais cadastradas.
* RF19 - Colaborador deve conseguir visualizar academias
> O colaborador deve ter acesso a uma lista de academias disponíveis.
* RF20 – Solicitar registro para o administrador do ThriveCorp
> O novo usuário ThriveCorp deve solicitar um registro para o administrador da plataforma incluí-lo na plataforma
* RF21 – Aprovar registro de usuário
> O administrador ThriveCorp deve ter a funcionalidade de aprovar novos cadastros de usuários.
* RF22 – Reprovar registro de usuário
> O administrador deve reprovar cadastros de novos usuários.
* RF23 – Aprovar solicitação de novas academias
> O administrador deve aprovar solicitações de cadastro de novas academias.
* RF24 – Reprovar solicitação de novas academias
> O administrador  deve reprovar solicitações de cadastro de novas academias.
* RF25 – Aprovar solicitação de novas empresas
> O administrador deve aprovar solicitações de novas empresas.
* RF26 – Reprovar solicitação de novas empresas
> O administrador deve reprovar solicitações de novas empresas.
* RF27 – Gerar extrato mensal para cobrança					     
> O administrador da plataforma deve gerar um extrato mensal consolidado com base nos acessos registrados, servindo como base para emissão da fatura que será enviada às empresas.
* RF28 - Enviar o extrato a empresa						                      
> O administrador deve enviar o extrato de cobrança às empresas

## Requisitos Não-Funcionais (RNF)
* RNF1 - Desempenho
> O sistema deve permitir que o prestador gerencie seus serviços e planos com respostas rápidas.
* RNF2 - Compatibilidade
> A plataforma deve ser acessível principalmente em desktops.
* RNF3 - Segurança
> O sistema deve garantir a segurança dos dados da empresa e dos colaboradores, utilizando criptografia e autenticação segura.
* RNF4 - Usabilidade
> A interface do administrador deve ser intuitiva, com menus claros e ações de gerenciamento simplificadas.

