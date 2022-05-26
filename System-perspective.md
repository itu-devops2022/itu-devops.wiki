## Design (Code level design, functions, modules, …)
### Application Stack
The initial MiniTwit application was written in Python 2. Due to us having to take over the application, we needed to decide on a programming language and web framework to use for the application rewrite.

To decide on a language we wanted to evaluate some current good choices for and decided to test 4 different programming languages and their frameworks for the purpose of measuring their usefulness and suitability for our project. 

Below we have summarised our main findings, with more explained in our decision log [x]

Our main choice was to choose between Elixir and Go. When testing Go, we experienced problems with bugs that we had difficulty debugging. We chose Elixir based on testability and the support for the Phoenix web framework.

### Choosing a database
The choice of programming language and framework affected the choice of database because of the ORM (Object Relational Mapper) framework Ecto. Ecto’s recommendation is PostgreSQL and since we have developer experience with this database, it is open source, performant and has a large development community behind it, we decided it was the best choice.

### Entrypoint
To ease and simplify the running and setup of the application and database, we wrote an entry point script. This shell script will make sure that the database exists before running and will run the required commands in order to boot application.
For running tests, we need a different environment/configuration which is the case for writing a separate entry point script.

### System Design
Below we have created a diagram showing the module level design of the new MiniTwit application. This is modelled based on Elixir modules and are based on an MVC design pattern.

