# AgendaPro --- Sistema de Agenda de Serviços

Sistema web para organização de usuários, profissionais, serviços e
configurações de horários de um estabelecimento. O projeto está sendo
desenvolvido como atividade acadêmica da disciplina de Web Servidor,
utilizando Laravel e banco de dados relacional.

O objetivo é aplicar conceitos de desenvolvimento web com PHP,
arquitetura MVC, rotas, controllers, views, persistência de dados,
autenticação, autorização, validação no servidor e relacionamento entre
entidades.

> **Estado do projeto:** esta documentação descreve o código presente
> nesta versão do repositório. O módulo de agendamentos ainda não está
> implementado; as estruturas de horários já iniciadas representam
> configurações de funcionamento do estabelecimento e da jornada dos
> profissionais, não agendamentos de clientes.

## Integrante

-   **JÚLIO ANDRÉ CAVALCANTE LEAL**

O projeto está sendo desenvolvido individualmente.

## Tecnologias utilizadas

-   **PHP 8.3 ou superior** --- linguagem utilizada pelo Laravel.
-   **Laravel 13** --- framework PHP responsável pela estrutura da
    aplicação, roteamento, ciclo de requisição, autenticação e
    integração com o banco de dados.
-   **MySQL/MariaDB** --- banco de dados relacional previsto para
    execução do projeto.
-   **Eloquent ORM** --- camada de mapeamento objeto-relacional
    utilizada para consultar e manipular os registros.
-   **Blade** --- mecanismo de templates do Laravel para construção das
    páginas.
-   **Composer** --- gerenciamento das dependências PHP e autoload das
    classes.
-   **Node.js e npm** --- gerenciamento das dependências de frontend.
-   **Vite** --- ferramenta de desenvolvimento e build dos arquivos CSS
    e JavaScript.
-   **HTML5 e CSS3** --- estrutura e apresentação das páginas.
-   **Tailwind CSS** --- dependência de frontend configurada no projeto.
-   **Git** --- controle de versão.

## Requisitos para execução

-   PHP 8.3 ou superior;
-   Composer;
-   MySQL ou MariaDB;
-   Node.js e npm;
-   extensões PHP exigidas pelo Laravel e pelo driver de banco
    utilizado;
-   navegador atualizado.

O projeto também contém configuração de banco SQLite no arquivo
`.env.example`, mas este guia considera a utilização de MySQL/MariaDB.

## Estrutura do projeto

Estrutura principal observada nesta versão:

``` text
agenda-servicos-laravel/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── CadastroController.php
│   │   │   ├── HorarioEstabelecimentoController.php
│   │   │   ├── LoginController.php
│   │   │   ├── ProfissionalController.php
│   │   │   ├── ServicoController.php
│   │   │   └── UsuarioController.php
│   │   └── Middleware/
│   │       └── VerificarTipoUsuario.php
│   ├── Models/
│   │   ├── HorarioEstabelecimento.php
│   │   ├── HorarioProfissional.php
│   │   ├── PausaProfissional.php
│   │   ├── Profissional.php
│   │   ├── Servico.php
│   │   └── User.php
│   └── Providers/
│
├── bootstrap/
│   └── app.php
│
├── config/
│   ├── app.php
│   ├── auth.php
│   └── database.php
│
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
│       ├── AdminUserSeeder.php
│       ├── DatabaseSeeder.php
│       ├── HorarioEstabelecimentoSeeder.php
│       └── ProfissionalTesteSeeder.php
│
├── public/
│   └── index.php
│
├── resources/
│   ├── css/
│   │   ├── auth/
│   │   ├── cadastro/
│   │   ├── dashboard/
│   │   ├── reset/
│   │   └── app.css
│   ├── js/
│   └── views/
│       ├── auth/
│       ├── components/
│       ├── dashboard/
│       ├── layout/
│       ├── layouts/
│       ├── profissionais/
│       ├── servicos/
│       └── usuarios/
│
├── routes/
│   ├── console.php
│   └── web.php
│
├── storage/
├── tests/
├── .env.example
├── artisan
├── composer.json
├── package.json
└── vite.config.js
```

### Organização das principais partes

-   **app/Http/Controllers:** recebe as requisições encaminhadas pelas
    rotas, executa validações e coordena as operações necessárias. Os
    controllers existentes tratam login, usuários, profissionais,
    serviços e consulta dos horários do estabelecimento.
-   **app/Http/Middleware:** contém verificações executadas antes de a
    requisição chegar à rota ou controller. O middleware
    `VerificarTipoUsuario` restringe o acesso conforme o tipo do usuário
    autenticado.
-   **app/Models:** contém os Models Eloquent que representam as
    entidades e seus relacionamentos com as tabelas do banco.
-   **database/migrations:** define a estrutura do banco de dados em
    código PHP, permitindo criar e reverter tabelas e alterações de
    forma versionada.
-   **database/seeders:** contém classes para inserir dados iniciais ou
    dados de teste.
-   **resources/views:** contém as páginas Blade. Os layouts concentram
    estruturas compartilhadas, enquanto as views específicas apresentam
    o conteúdo de cada módulo.
-   **resources/css e resources/js:** concentram os arquivos de frontend
    processados pelo Vite.
-   **routes/web.php:** define as URLs, os métodos HTTP, os controllers
    responsáveis e os middlewares aplicados.
-   **bootstrap/app.php:** configura a inicialização da aplicação e
    registra o alias `tipo` para o middleware de autorização.
-   **public:** é o diretório público e contém o ponto de entrada HTTP
    da aplicação.
-   **config:** reúne configurações do framework, incluindo autenticação
    e banco de dados.
-   **storage:** armazena arquivos internos da aplicação, como logs,
    cache e sessões, conforme a configuração utilizada.

## Arquitetura e fluxo de uma requisição

O projeto utiliza a arquitetura MVC (Model-View-Controller),
disponibilizada pelo Laravel.

De forma simplificada, o fluxo de uma requisição é:

``` text
Navegador
    |
    v
public/index.php
    |
    v
Inicialização do Laravel
    |
    v
routes/web.php
    |
    v
Middleware (quando configurado)
    |
    v
Controller
    |
    +------> Model / Eloquent ------> Banco de dados
    |
    v
View Blade
    |
    v
Resposta ao navegador
```

### Por que utilizar MVC?

A separação de responsabilidades facilita a manutenção e a compreensão
do sistema:

-   **Model:** representa os dados e os relacionamentos com o banco.
-   **View:** apresenta os dados ao usuário, utilizando Blade.
-   **Controller:** coordena o processamento da requisição, valida os
    dados e define a resposta.

Essa separação evita concentrar consultas SQL, regras de processamento e
HTML em um único arquivo.

### Por que utilizar Controllers?

As rotas encaminham as requisições para métodos específicos dos
controllers. Por exemplo, `LoginController@index` apresenta a tela de
login, enquanto `LoginController@autenticar` recebe e processa as
credenciais.

Isso mantém o arquivo de rotas responsável pelo mapeamento das URLs, em
vez de concentrar nele todo o processamento da aplicação.

### Por que utilizar Blade?

Blade permite reutilizar estruturas HTML por meio de layouts, seções e
componentes.

No projeto, `layouts/auth.blade.php` define a estrutura compartilhada
das páginas de autenticação. As páginas podem utilizar `@extends`,
preencher áreas com `@section` e inserir conteúdo com `@yield`.

O layout principal `layouts/app.blade.php` reúne elementos
compartilhados das páginas internas, como cabeçalho, menu lateral e área
de conteúdo.

## Banco de dados e persistência

A aplicação utiliza migrations para descrever a estrutura do banco de
dados. Em vez de depender exclusivamente de um arquivo SQL manual, as
alterações são registradas em arquivos PHP e executadas pelo Artisan.

### Tabelas identificadas nas migrations

  -----------------------------------------------------------------------
  Tabela                              Finalidade
  ----------------------------------- -----------------------------------
  `users`                             Armazena os usuários que acessam o
                                      sistema, incluindo nome, e-mail,
                                      senha e tipo.

  `profissionais`                     Armazena informações complementares
                                      dos profissionais e referencia um
                                      usuário.

  `servicos`                          Armazena nome, descrição, duração,
                                      preço e situação do serviço.

  `profissional_servico`              Tabela intermediária do
                                      relacionamento muitos-para-muitos
                                      entre profissionais e serviços.

  `horarios_estabelecimento`          Armazena os horários de
                                      funcionamento do estabelecimento
                                      por dia da semana.

  `horarios_profissionais`            Armazena os dias e intervalos em
                                      que cada profissional trabalha.

  `pausas_profissionais`              Armazena pausas vinculadas a um
                                      horário de trabalho do
                                      profissional.

  `sessions`                          Armazena sessões quando utilizado o
                                      driver de sessão baseado em banco.

  `password_reset_tokens`             Estrutura prevista pelo esqueleto
                                      do Laravel para tokens de
                                      redefinição de senha.
  -----------------------------------------------------------------------

### Relacionamentos do Eloquent

Os Models definem relacionamentos para que o sistema possa consultar
entidades relacionadas sem escrever manualmente todas as junções SQL.

-   **User e Profissional:** relacionamento um-para-um (`hasOne` /
    `belongsTo`). Um profissional está associado a um usuário.
-   **Profissional e Servico:** relacionamento muitos-para-muitos
    (`belongsToMany`), utilizando a tabela intermediária
    `profissional_servico`.
-   **Profissional e HorarioProfissional:** relacionamento
    um-para-muitos (`hasMany`).
-   **HorarioProfissional e PausaProfissional:** relacionamento
    um-para-muitos (`hasMany`).

O relacionamento entre profissional e serviço permite que um
profissional esteja associado a vários serviços e que um serviço possa
ser realizado por vários profissionais.

### Por que utilizar Eloquent ORM?

O Eloquent é o ORM nativo do Laravel. Ele permite trabalhar com
registros do banco por meio de objetos e métodos dos Models.

Exemplo utilizado no projeto:

``` php
$servicos = Servico::query()
    ->orderBy('nome')
    ->get();
```

Nesse exemplo, o Eloquent consulta os serviços e ordena os resultados
pelo nome. O retorno pode ser enviado à View para apresentação.

O uso do ORM reduz a necessidade de escrever SQL manual em operações
comuns e facilita a definição de relacionamentos.

## Autenticação e autorização

### Autenticação

O projeto utiliza o sistema de autenticação do Laravel por meio da
facade `Auth`.

O fluxo implementado em `LoginController` é:

1.  Receber o formulário enviado por POST.
2.  Validar se o e-mail e a senha foram informados e se o e-mail possui
    formato válido.
3.  Montar as credenciais esperadas pelo mecanismo de autenticação.
4.  Executar `Auth::attempt()`.
5.  Em caso de sucesso, regenerar a sessão e redirecionar para o
    dashboard.
6.  Em caso de falha, retornar à tela anterior com uma mensagem de erro.

O campo do formulário é chamado `senha`, mas o controller o converte
para a chave `password`, que é o nome do atributo utilizado pelo
mecanismo de autenticação padrão do Laravel.

No logout, o sistema executa `Auth::logout()`, invalida a sessão e
regenera o token CSRF.

### Armazenamento de senhas

O Model `User` define o cast `password` como `hashed`. Dessa forma, ao
atribuir uma senha ao usuário por meio do Model, o Laravel aplica o hash
antes de armazená-la.

A senha não deve ser armazenada em texto puro. O processo de
autenticação compara a senha informada com o hash armazenado.

### Autorização por tipo de usuário

Além de verificar se o usuário está autenticado, o projeto possui um
middleware próprio chamado `VerificarTipoUsuario`.

O alias `tipo` é registrado em `bootstrap/app.php`. As rotas
administrativas utilizam, por exemplo:

``` php
Route::middleware('tipo:administrador')->group(function () {
    // Rotas restritas ao tipo administrador
});
```

O middleware consulta o tipo do usuário autenticado. Se o tipo não
corresponder ao permitido, a aplicação retorna uma resposta HTTP 403
(acesso proibido).

A autenticação responde à pergunta "quem está acessando?". A autorização
responde "o que esse usuário pode acessar?".

## Validação e integridade dos dados

Os controllers utilizam `$request->validate()` para validar dados
recebidos dos formulários no servidor.

Exemplos de regras existentes:

-   campos obrigatórios com `required`;
-   validação de e-mail com `email`;
-   limite de caracteres com `max`;
-   valores numéricos com `numeric`;
-   duração mínima com `min:1`;
-   unicidade de e-mail com `unique`;
-   confirmação de senha com `confirmed`;
-   validação de valores permitidos com `in`;
-   validação de registros relacionados com `exists`.

Quando a validação falha, o Laravel interrompe o processamento normal e
redireciona de volta com os erros disponíveis para a View.

As migrations também contribuem para a integridade dos dados com chaves
estrangeiras, restrições de unicidade e valores padrão.

## Transações de banco de dados

Os controllers de usuários e profissionais utilizam `DB::transaction()`
em operações que envolvem mais de uma gravação.

Por exemplo, ao cadastrar um profissional, o sistema cria primeiro um
usuário e depois cria o registro complementar de profissional
relacionado a ele.

A transação garante que as operações sejam tratadas como uma unidade: se
uma operação dentro da transação falhar, as alterações são revertidas.
Isso evita, por exemplo, manter um usuário criado sem o respectivo
registro de profissional quando ambos fazem parte da mesma operação.

## Frontend: Blade, CSS e Vite

As páginas são construídas com Blade e os estilos estão organizados em
`resources/css`.

O arquivo `resources/css/app.css` funciona como ponto de entrada dos
estilos e importa arquivos específicos, como reset, login e dashboard.

O Vite é configurado em `vite.config.js` para processar os arquivos de
frontend. Nas views, a diretiva `@vite` inclui os arquivos compilados ou
servidos pelo ambiente de desenvolvimento.

Essa organização permite separar estilos por área da aplicação e manter
os arquivos de apresentação fora dos controllers e models.

## Funcionalidades presentes nesta versão

### Autenticação

-   [x] Exibição da tela de login.
-   [x] Validação dos campos de e-mail e senha no servidor.
-   [x] Tentativa de autenticação com `Auth::attempt()`.
-   [x] Regeneração da sessão após login bem-sucedido.
-   [x] Mensagem de erro em caso de credenciais inválidas.
-   [x] Logout com invalidação da sessão.

### Usuários

-   [x] Listagem de usuários.
-   [x] Exibição do formulário de cadastro.
-   [x] Cadastro de usuários.
-   [x] Exibição do formulário de edição.
-   [x] Atualização de usuários.
-   [x] Exclusão de usuários.
-   [x] Impedimento de exclusão do próprio usuário autenticado.
-   [x] Restrição das rotas de usuários ao tipo administrador.

### Profissionais

-   [x] Listagem de profissionais.
-   [x] Exibição do formulário de cadastro.
-   [x] Cadastro de profissional associado a um usuário.
-   [x] Edição de dados do profissional e de seu usuário relacionado.
-   [x] Associação de serviços ao profissional.
-   [x] Atualização das associações com `sync()`.
-   [x] Controle de situação ativo/inativo.
-   [x] Restrição das rotas ao tipo administrador.

### Serviços

-   [x] Listagem de serviços.
-   [x] Exibição do formulário de cadastro.
-   [x] Cadastro de serviços.
-   [x] Exibição do formulário de edição.
-   [x] Atualização de serviços.
-   [x] Controle de situação ativo/inativo.
-   [x] Validação de nome, duração e preço.
-   [x] Restrição das rotas ao tipo administrador.

### Configuração de horários

-   [x] Model para horários de funcionamento do estabelecimento.
-   [x] Model para horários de trabalho dos profissionais.
-   [x] Model para pausas dos profissionais.
-   [x] Migrations para as três estruturas.
-   [x] Seeder inicial dos dias da semana do estabelecimento.
-   [x] Controller inicial para consulta dos horários do
    estabelecimento.

> A existência dessas estruturas não significa que o fluxo de
> agendamento esteja concluído. Nesta versão, ainda não há entidade,
> controller, rotas e telas funcionais para registrar e gerenciar
> agendamentos de clientes.

## Seeders e dados iniciais

O projeto possui seeders para inserir dados iniciais:

-   `AdminUserSeeder`: cria um usuário administrador caso o e-mail ainda
    não exista.
-   `ProfissionalTesteSeeder`: cria um usuário de teste do tipo
    profissional.
-   `HorarioEstabelecimentoSeeder`: cria os registros dos dias da
    semana, com valores iniciais de funcionamento.

O `DatabaseSeeder` atualmente cria um usuário de teste
(`test@example.com`). Os demais seeders existem separadamente e precisam
ser chamados explicitamente ou adicionados ao `DatabaseSeeder` para
serem executados em conjunto.

Para executar um seeder específico:

``` bash
php artisan db:seed --class=AdminUserSeeder
```

Para executar o seeder principal:

``` bash
php artisan db:seed
```

**Atenção:** o usuário administrador inicial definido no
`AdminUserSeeder` utiliza `admin@agendapro.com` e senha `123456`. Essa
credencial é destinada ao ambiente acadêmico/local e deve ser alterada
em qualquer ambiente real.

## Instalação e configuração

### 1. Clonar o projeto

``` bash
git clone URL_DO_REPOSITORIO
cd agenda-servicos-laravel
```

### 2. Instalar dependências PHP

``` bash
composer install
```

### 3. Criar o arquivo de ambiente

No Windows:

``` bash
copy .env.example .env
```

No Linux/macOS:

``` bash
cp .env.example .env
```

Gerar a chave da aplicação:

``` bash
php artisan key:generate
```

### 4. Criar e configurar o banco de dados

Crie um banco de dados MySQL/MariaDB, por exemplo:

``` sql
CREATE DATABASE agenda_servicos;
```

No arquivo `.env`, configure a conexão:

``` env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=agenda_servicos
DB_USERNAME=root
DB_PASSWORD=
```

Ajuste usuário e senha conforme a instalação local do MySQL/MariaDB.

### 5. Executar as migrations

``` bash
php artisan migrate
```

Esse comando cria as tabelas definidas nos arquivos de migration.

Para inserir os dados iniciais, execute os seeders necessários, por
exemplo:

``` bash
php artisan db:seed --class=AdminUserSeeder
php artisan db:seed --class=HorarioEstabelecimentoSeeder
```

O seeder de profissional de teste pode ser executado quando necessário:

``` bash
php artisan db:seed --class=ProfissionalTesteSeeder
```

### 6. Instalar dependências de frontend

``` bash
npm install
```

Para desenvolvimento com atualização automática dos assets:

``` bash
npm run dev
```

Para gerar os arquivos de produção:

``` bash
npm run build
```

### 7. Executar a aplicação

Em outro terminal, na raiz do projeto:

``` bash
php artisan serve
```

Acesse:

``` text
http://127.0.0.1:8000
```

O servidor do Vite (`npm run dev`) deve permanecer em execução durante o
desenvolvimento para processar e servir os assets configurados.

## Comandos úteis do Artisan

  ------------------------------------------------------------------------------------
  Comando                                          Finalidade
  ------------------------------------------------ -----------------------------------
  `php artisan serve`                              Inicia o servidor local de
                                                   desenvolvimento.

  `php artisan make:controller NomeController`     Cria um controller.

  `php artisan make:model Nome`                    Cria um Model.

  `php artisan make:migration nome_da_migration`   Cria uma migration.

  `php artisan migrate`                            Executa migrations pendentes.

  `php artisan migrate:rollback`                   Reverte o último lote de
                                                   migrations.

  `php artisan migrate:status`                     Exibe o estado das migrations.

  `php artisan db:seed`                            Executa o seeder principal.

  `php artisan route:list`                         Lista as rotas registradas.

  `php artisan optimize:clear`                     Limpa caches de otimização.

  `php artisan test`                               Executa os testes automatizados.
  ------------------------------------------------------------------------------------

## Decisões técnicas: como explicar ao professor

### Por que Laravel em vez de PHP puro?

O Laravel fornece uma estrutura consolidada para organizar aplicações
web. Ele já oferece recursos como roteamento, controllers, ORM,
migrations, autenticação, validação, sessões, middleware e templates.

A escolha reduz a necessidade de implementar manualmente funcionalidades
estruturais e permite concentrar o desenvolvimento nas regras e nos
módulos do sistema.

### Por que usar migrations?

Migrations registram a evolução do banco de dados no próprio código do
projeto. Assim, a estrutura pode ser recriada em outro ambiente e as
alterações ficam versionadas junto com a aplicação.

### Por que usar Eloquent?

O Eloquent permite consultar e manipular registros utilizando Models e
relacionamentos. Isso torna o código mais integrado à arquitetura
Laravel e reduz consultas SQL manuais em operações comuns.

### Por que usar middleware?

Middleware permite aplicar verificações antes de executar uma rota. No
projeto, ele é utilizado para restringir determinadas funcionalidades
aos usuários do tipo administrador, evitando repetir essa checagem em
cada método de controller.

### Por que utilizar `DB::transaction()`?

Algumas operações envolvem mais de uma gravação relacionada. A transação
garante consistência: todas as operações são confirmadas em conjunto ou
revertidas em caso de falha.

### Por que separar layouts e componentes Blade?

Layouts evitam repetir a estrutura geral das páginas. Componentes
permitem reutilizar partes da interface, como cabeçalho e menu lateral.
Isso facilita alterações visuais e mantém as views específicas mais
focadas no conteúdo de cada página.

## Estado atual e limitações conhecidas

Esta seção representa o que foi possível verificar no código incluído no
ZIP analisado.

-   [x] Projeto estruturado com Laravel 13.
-   [x] Rotas web configuradas.
-   [x] Controllers de login, usuários, profissionais e serviços.
-   [x] Models Eloquent para usuários, profissionais, serviços e
    horários.
-   [x] Migrations para usuários, profissionais, serviços e estruturas
    de horários.
-   [x] Relacionamentos entre usuários e profissionais.
-   [x] Relacionamento muitos-para-muitos entre profissionais e
    serviços.
-   [x] Autenticação com o mecanismo nativo do Laravel.
-   [x] Middleware próprio para autorização por tipo de usuário.
-   [x] Layouts e views Blade para login, dashboard, usuários,
    profissionais e serviços.
-   [x] Vite configurado para CSS e JavaScript.
-   [x] Seeders iniciais criados.
-   [ ] Módulo completo de cadastro e gerenciamento de agendamentos.
-   [ ] Regras para impedir conflito de horários entre agendamentos.
-   [ ] Integração completa dos horários de funcionamento com a criação
    de agendamentos.
-   [ ] Telas e rotas completas de gerenciamento dos horários do
    estabelecimento e dos profissionais.
-   [ ] Fluxo de cadastro público de conta concluído.
-   [ ] Testes automatizados específicos para os módulos implementados.
-   [ ] Revisão final de segurança, permissões e validações.

### Pontos que merecem revisão antes da entrega

1.  **Seeder principal:** `DatabaseSeeder` ainda não chama
    `AdminUserSeeder`, `HorarioEstabelecimentoSeeder` ou
    `ProfissionalTesteSeeder`. Portanto, executar apenas
    `php artisan db:seed` não cria necessariamente esses registros. É
    possível chamar os seeders individualmente ou registrar as chamadas
    no seeder principal.
2.  **Cadastro público:** existe `CadastroController`, mas a view
    `auth.cadastro` não aparece no conteúdo deste pacote e não há rota
    de cadastro público registrada em `routes/web.php`.
3.  **Horários:** existe `HorarioEstabelecimentoController`, mas não há
    rota correspondente registrada no arquivo de rotas analisado. Também
    não foram encontradas telas Blade de horários no pacote.
4.  **Dashboard:** a rota `/dashboard` retorna diretamente a view
    `dashboard.index` por uma função na definição da rota, sem utilizar
    um controller específico.
5.  **Acesso aos módulos:** no arquivo de rotas atual, usuários,
    serviços e profissionais estão dentro do middleware
    `tipo:administrador`. Portanto, o tipo profissional não possui
    acesso a essas rotas nesta versão.
6.  **Banco de dados:** o `.env.example` está configurado inicialmente
    para SQLite. Para executar com MySQL/MariaDB, é necessário ajustar
    as variáveis `DB_*` no arquivo `.env`.
7.  **Credenciais de demonstração:** o seeder administrativo utiliza uma
    senha inicial conhecida. Ela deve ser alterada e não deve ser
    reutilizada em produção.
8.  **Agendamentos:** as tabelas de horários não substituem uma tabela
    de agendamentos. Ainda será necessário modelar o agendamento em si e
    implementar suas regras e operações.

## Considerações finais

O AgendaPro está em desenvolvimento e esta versão concentra a estrutura
inicial da aplicação Laravel, autenticação, controle de acesso por tipo
de usuário e operações de cadastro e edição de usuários, profissionais e
serviços.

Também foram criadas estruturas para representar os horários de
funcionamento do estabelecimento e a disponibilidade semanal dos
profissionais. Essas estruturas constituem uma base para a futura
implementação da agenda, mas o cadastro e o gerenciamento efetivo dos
agendamentos ainda não fazem parte desta versão.

O desenvolvimento utiliza recursos nativos do Laravel para manter a
aplicação organizada, facilitar a manutenção e aplicar os conceitos
estudados na disciplina de Web Servidor.
