# Modelagem

Foi elaborado um MER para o banco de dados, o arquivo editável pode ser baixado [aqui](https://github.com/user-attachments/files/26099847/Sanca.Brecho.drawio).

![sanca-mer](https://github.com/user-attachments/assets/d5ca8032-b432-4d13-94a5-85a2fea58607)

# Implementação

O [SGDB](https://pt.wikipedia.org/wiki/Sistema_de_gerenciamento_de_banco_de_dados) utilizado foi o [PostgreSQL](https://www.postgresql.org/), sendo manipulado com o [Go](https://go.dev/), mais especificamente com [GORM](https://gorm.io/index.html), que evita escrever [SQL](https://pt.wikipedia.org/wiki/SQL) manualmente.

****Diretórios importantes:****
- [models](https://github.com/USPCodeLabSanca/sanca-brecho/tree/main/backend/internal/models): contém a definição do Esquema Lógico do banco de dados, em termos práticos, as entidades e atributos do MER;
- [repository](https://github.com/USPCodeLabSanca/sanca-brecho/tree/main/backend/internal/repository): contém a conexão entre BD e Backend, a migração das structs para entidades e a geração de __mock data__ para desenvolvimento.