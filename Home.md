# EOCutils

EOCutils é uma biblioteca C# que fornece uma interface de linha de comando (CLI) para interagir com bancos de dados SQLite. Este projeto visa facilitar o uso do SQLite em aplicações C#, oferecendo uma API intuitiva e bem documentada.

## Funcionalidades

- **Conexão e desconexão**: Estabeleça e encerre conexões com bancos de dados SQLite de forma simples.
- **Execução de comandos SQL**: Execute instruções SQL diretamente através da CLI.
- **Consulta de dados**: Recupere e manipule dados armazenados no banco de dados.
- **Tratamento de erros**: Mecanismos integrados para lidar com exceções e erros comuns durante operações com o banco de dados.

## Instalação

Para instalar a biblioteca, execute o seguinte comando no terminal:

```bash
dotnet add package SQLiteAPI --version (numero da versão)
```

## Uso

Após a instalação, você pode utilizar a biblioteca em seu projeto C#. Abaixo está um exemplo básico de como estabelecer uma conexão e executar uma consulta:

```csharp
using SQLiteAPI;

class Program
{
    static void Main(string[] args)
    {
        // Inicializa a conexão com o banco de dados
        var db = new SQLiteConnection("Data Source=meu_banco_de_dados.db");
        db.Open();

        // Executa uma consulta
        var command = new SQLiteCommand("SELECT * FROM minha_tabela", db);
        var reader = command.ExecuteReader();

        while (reader.Read())
        {
            Console.WriteLine($"Coluna1: {reader["coluna1"]}, Coluna2: {reader["coluna2"]}");
        }

        // Fecha a conexão
        db.Close();
    }
}
```

## Contribuição

Contribuições são bem-vindas! Se você encontrar problemas ou tiver sugestões de melhorias, sinta-se à vontade para abrir issues ou enviar pull requests no repositório do projeto.

## Licença

Este projeto está licenciado sob a licença MIT. Para mais detalhes, consulte o arquivo `LICENSE` no repositório.

---

Para mais informações e acesso ao código-fonte, visite o repositório oficial no GitHub: [https://github.com/skysnowflok/EOCutils](https://github.com/skysnowflok/EOCutils)
