# Let's start

**Passo 1 - Criando o projeto no Eclipse**
* No eclipse, baixe o master do Projeto e crie uma branch chamada: **EasyAcceptEx001002**.
> Como criar o projeto no Eclipse?
> Clique com o botão direito no **Project Explorer**, no menu de contexto clique em **Import**, escolha a opção **Project from Git** e clique em **Next**. Na sequência, escolha a opção **Clone URI**.No campo **URI** informe: https://github.com/ernanics/bankapp-EasyAccept.git. Clique em **Next**, **Next**, **Next**.
>
> Feito o clone do repositório, selecione a opção **Import using the New Project wizard** e clique em **Finish**
>
> No **Project Wizard** selecione a opção **Java Project** e clique em **Next**.
>
> Desmarque a opção **Use default location** e preencha o campo **Location** com o caminho onde o eclipse fez o clone do projeto Git, por exemplo: C:\Users\username\git\bankapp-EasyAccept, automaticamente o campo **Project name** será preenchido com bankapp-EasyAccept. Clqie em **Finish**
>
> No *Project Explorer*, clique com o botão direito sobre o projeto. No menu de contexto clique em: **Build Path** -> **Configure Build Path**. Verifique se a Library JUnit está adicionado ao projeto, se não estiver: Clique em **Add Library**, selecione **JUnit**, clique em **Next** e selecione JUnit4. Verifique também se todos os jars da pasta lib do projeto também estão no build path. Para isso, clique em **Add JARSs...**, abra a pasta **lib** do projeto **bankapp-EasyAccept** e verifique que todos os jars já estão no build path.
>
> Finalizada a configuração, faça um clean no projeto (**Project**-> **Clean**).
>
> Agora clique com o botão direito sobre o projeto. No menu de contexto acione: **Team**->**Switch To**->**New Branch...**
>
> Preencha o campo **Branch name** com **EasyAcceptEx001002** e clique em **Finish**
>
> Pronto! O Projeto está configurado e você está trabalhando em uma branch própria.


**Passo 2 - Execução de Testes**
* Dentro de **src/test/java** procure o package **br.ufsc.bank.easyaccept**, clique com o botão direito sobre o arquivo **EasyAcceptATMTestRunner.java** e selecione a opção  **Run As**->**Java Application**, faça o mesmo para o arquivo **EasyAcceptLoanTestRunner.java**

**Passo 3 - Codificação do glue code**
* Ao executar os testes você deve ter observado que retornou erro, isto porque, o glue code não foi implementado. No **EasyAccept** o glue code é chamado de Façade. Então, implemente as classes **ATMFacade** e **LoanFacade** que estão no pacote **br.ufsc.bank.easyaccept.facade**.

Mais informações em: http://easyaccept.sourceforge.net