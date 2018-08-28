Experimento: "Securing FrameWeb: Adição de Suporte a Role-based Access Control em um Método de Desenvolvimento para Engenharia Web Baseado em Frameworks".

Segue um passo a passo para criação de uma configuração minima de RBAC dentro do editor FrameWeb.

Entity Model:

1. Copia o arquivo FrameWeb-Editor-Auth\3. Linguagens de Programação\JAVA.frameweb para dentro do projeto e dar f5.

2. Criar o Modelo de Entidades e dar dois cliques nele.

3. Para implementarmos RBAC precisamos criar as 3 classes auth presentes na seção Domain: AuthUserClass, AuthRoleClass e AuthPermissionClass.

4. Deve-se adicionar um atributo ID para a classe User, as outras duas devem ter o proprio nome como identificador único, assim garantimos consistência.

5. Adicionar os Tipos de cada atributo, String deve ser usado para os atributos nome.

6. Criar as relações N x N entre User x Roles e Roles x Permission.