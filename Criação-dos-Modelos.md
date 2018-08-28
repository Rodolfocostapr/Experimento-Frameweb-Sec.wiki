Experimento: "Securing FrameWeb: Adição de Suporte a Role-based Access Control em um Método de Desenvolvimento para Engenharia Web Baseado em Frameworks".

Segue um passo a passo para criação de uma configuração minima de RBAC dentro do editor FrameWeb.

Entity Model:
1. Copia o arquivo FrameWeb-Editor-Auth\3. Linguagens de Programação\JAVA.frameweb para dentro do projeto e dar f5.

2. Criar o Modelo de Entidades e dar dois cliques nele.

3. Para implementarmos RBAC precisamos criar as 3 classes auth presentes na seção Domain: AuthUserClass, AuthRoleClass e AuthPermissionClass.

4. Deve-se adicionar um atributo ID para a classe User, as outras duas devem ter o proprio nome como identificador único, assim garantimos consistência.

5. Adicionar os Tipos de cada atributo, String deve ser usado para os atributos nome.

6. Criar as relações N x N entre User x Roles e Roles x Permission.

Aplication Model:
1. Criar uma Interface.

2. Criar uma classe AuthServiceClass.

3. Ao selecionar e digitar pode-se definir o nome da permissão a ser associada a classe, para alterar o nome da classe deve-se usar a janela de propriedades do editor.

4. Adicionar um authServiceMethod.

5. Ao selecionar e digitar pode-se definir o nome da permissão a ser associada ao método, para alterar o nome da classe deve-se usar a janela de propriedades do editor.

Navigation Model:
1. Criar um pacote View.

2. Criar a página de Login.

3. Criar um auth form e usar conectar com a página de login através de um navigation composition.

4. Apagar os atributos do auth form (devido a implementação JAAS).

5. Criar o pacote controller e um controlador.

6. Adicionar um AuthProcessingMethod.

7. Definir o AuthProcessingMethod do passo anterior como action do login form, através de uma front controller dependency.

8. Definir as paginas de erro e de sucesso através das depedências authsuccessurl e authfailureurl.