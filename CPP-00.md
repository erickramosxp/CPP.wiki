- Namespaces
- Classes
- Member functions
- Stdio streams
- Initialization lists
- Static
- Const
- Other basic stuf

# Namespaces

Namespaces em C++ são usados para organizar código e evitar conflitos de nome entre funções, classes e variáveis de diferentes bibliotecas. Eles ajudam a distinguir elementos com o mesmo nome que pertencem a espaços de nome distintos. Isso é útil quando diferentes bibliotecas ou módulos possuem métodos ou classes com nomes idênticos.

Ao utilizar namespaces, podemos especificar explicitamente de onde um identificador vem, por exemplo:
```
std::cout << "Olá, mundo!" << std::endl;
```
Aqui, ```std``` é o namespace que contém ```cout``` e ```endl```, que pertencem à biblioteca padrão do C++.

Caso contrário, precisaríamos importar todo o namespace com:
```
using namespace std;
```
No entanto, nos exercícios não é permitido usar using namespace <nome do namespace>, pois isso pode causar ambiguidade e dificultar a identificação da origem dos elementos usados no código. Em vez disso, devemos referenciar os nomes completos, como ```std::cout```, ```std::vector```, etc.

# Classes

Uma classe é um modelo (ou molde) para criar objetos. Um objeto é uma instância de uma classe, ou seja, um elemento real baseado no modelo definido pela classe.

Dentro de uma classe, temos:

- Atributos → São as variáveis que armazenam informações sobre o objeto.
- Métodos → São as funções dentro da classe que definem o comportamento do objeto.

# Member functions

As member functions são funções que pertencem a uma classe e podem acessar e modificar os atributos dessa classe.

Elas definem o comportamento dos objetos e podem ser chamadas a partir de uma instância da classe.

### Tipos de Member Functions
1. Funções normais → Definidas dentro da classe.
2. Funções definidas fora da classe → Apenas declaradas na classe e implementadas fora dela.
3. Funções const → Não modificam os atributos do objeto.
4. Funções static → Pertencem à classe, não ao objeto.

# Stdio streams

As Stdio Streams (ou fluxos de entrada e saída padrão) são a forma como o C++ gerencia a comunicação entre o programa e dispositivos externos, como teclado, monitor e arquivos.

O C++ utiliza a biblioteca <iostream> para lidar com streams.

Um stream é um fluxo de dados que pode ser de entrada (input) ou de saída (output).

- Entrada (Input Stream - cin) → Dados fluem do teclado para o programa.
- Saída (Output Stream - cout) → Dados fluem do programa para a tela.

```cpp
#include <iostream>

int main() {
    std::string nome;
    
    std::cout << "Digite seu nome: ";
    std::cin >> nome;
    
    std::cout << "Olá, " << nome << "!" << std::endl;
    
    return 0;
}
```

- ```cout``` envia a mensagem para o console.
- ```cin``` recebe a entrada do usuário.
- ```std::endl``` ou ```\n``` quebra a linha.

# Initialization Lists

Initialization Lists (listas de inicialização) são usadas para inicializar membros de uma classe antes da execução do corpo do construtor. Elas permitem inicializar variáveis diretamente, antes que qualquer código do construtor seja executado.

```cpp
#include <iostream>

class Pessoa {
private:
    std::string nome;
    int idade;
public:
    // Usando Initialization List para inicializar os atributos
    Pessoa(std::string n, int i) : nome(n), idade(i) { }
    
    void mostrar() {
        std::cout << "Nome: " << nome << ", Idade: " << idade << std::endl;
    }
};

int main() {
    Pessoa p("Alice", 25);
    p.mostrar();
    return 0;
}
```

- ```: nome(n), idade(i)``` inicializa os atributos antes do construtor executar qualquer código.