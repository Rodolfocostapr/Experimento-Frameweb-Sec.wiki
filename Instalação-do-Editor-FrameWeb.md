Experimento: "Securing FrameWeb: Adição de Suporte a Role-based Access Control em um Método de Desenvolvimento para Engenharia Web Baseado em Frameworks".

Segue o passo a passo para instalação do editor frameweb modificado para suporte a segurança:
1. O primeiro passo é instalar o Obeo Designer, um ready-to-use package do Eclipse próprio para modelagem. https://www.obeodesigner.com/en/download

2. Com o Obeo Designer instalado e iniciado acesse: Help>"Install New Software", deixe o campo Work With com a opção: --All Available sites. depois busque/selecione os componentes UML.

3. Após os passos anteriores, é hora de instalar os meta-modelos da linguagem FrameWeb, fazendo o download dos arquivos deste repositório, e importando no Obeo Designer através da opção Import > "Existing Projects into Workspace", deverão ser importadas as seguintes pastas:
   - FrameWeb-Editor-Auth/Core/br.ufes.inf.nemo.FrameWeb_Martins2015.edit
   - FrameWeb-Editor-Auth/Core/br.ufes.inf.nemo.FrameWeb_Martins2015.editor
   - FrameWeb-Editor-Auth/Core/br.ufes.inf.nemo.FrameWeb_Martins2015

4. Para a instalação e utilização da ferramenta tendo como base estes meta-modelos, clique com o botão direito no projeto br.ufes.inf.nemo.FrameWeb_Martins2015.editor e selecione "Run As">"Eclipse Application".

5. Neste ambiente, repita o passo Import > "Existing Projects into Workspace" e importe agora a pasta Core/br.ufes.inf.nemo.FrameWeb_Martins2015.design e os projetos existentes que deseja trabalhar.

6. Selecione New>Modeling Project para criar um novo projeto.

7. Dentro do projeto criado selecione New>Other>"FrameWeb Model" e escolha a opção "Project" no campo "Model Object" para a criação de um novo modelo FrameWeb.

8. Após a criação do arquivo .frameweb clique com o botão direito no Projeto e em "ViewPoints Selection" selecione o FrameWebViewpoint.

9. Agora, ao expandirmos o .frameweb e clicarmos com botão direito verememos a opção "New Representation", ao selecionarmos a mesma o editor será aberto e estará pronto para uso.