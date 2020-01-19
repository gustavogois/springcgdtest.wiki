# Apresentação sobre Automação de Teste na CGD

## Criação do Projeto Spring

- Visualizar pom, external libraries
- Context Text já criado pelo Spring
    - Executar e verificar como o resultado é exibido no IJ

## [Mostrar pela primeira vez um teste com JUnit](https://github.com/gustavogois/springcgdtest/issues/1)

## Testes, Continuous Integration e Continuous Deployment

Continuous integration (CI) é uma prática de desenvolvimento onde os desenvolvedores integram código em um repositório compartilhado diversas vezes, diariamente. Builds são automaticamente geradas a cada commit, permitindo que as equipes detectem problemas antecipadamente.

Uma das práticas de CI, por Martin Fowler: "Sua build deve ser auto testável".

Continuous Deployment (CD):
- Automaticamente são realizadas implantações, após todos os testes de CI terem sido executados. Com CD, mudanças são automaticamente levadas a produção.
    - Ocorre a cada commit
    - Idealmente 100% automatizada
    - Pode incluir uma staging area onde testes de automação adicionais são executados
    - Comumente confundida com CD
- Requer um alto grau de automação em teste e deployment!

## TDD

### Referência: TDD By Example, Kent Beck

### [Exemplo: Calculadora que aceite valores em euro e em real (1 real = 0,22 euro)](https://github.com/gustavogois/springcgdtest/issues/2)

1. €5 * 2 = €10

- Crie a classe de teste: 

```
public class MoneyTest {
    @Test
    void multiplicationTest() {
        Euro cinco = new Euro(5);
        cinco.times(2);
        assertEquals(10, cinco.amount);
    }
}
```

- Resolva (apenas!) os problemas de compilação
- Execute o teste. Ele falhará.
- Faça o teste passar com o menor esforço!
- Refatore (não precisa preocupar-se agora... A refatoração pode vir aos poucos)

2. Organize uma to-do list

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount"
- Euro side effects?
- Money Rounding?

3. [Euro side effects](https://github.com/gustavogois/springcgdtest/issues/3)

- Crie uma outra multiplicação e analise o resultado. Qual o problema?

- O problema é que o objeto Euro é mutável. Torne-o imutável. 

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount"
- Euro side effects? (DONE)
- Money Rounding?

4. [Equal](https://github.com/gustavogois/springcgdtest/issues/4)

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount"
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)

5. [Privacy amount](https://github.com/gustavogois/springcgdtest/issues/5)

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)

6. [Operações em Real](https://github.com/gustavogois/springcgdtest/issues/6)

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)
- Operações em Real (DONE)

7. [Commom equals](https://github.com/gustavogois/springcgdtest/issues/7)

Vamos criar uma classe Money, que será super classe para as demais moedas, e levar o método comum para lá

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)
- Operações em Real (DONE)
- Euro/Real Duplicação
- Common Equals (DONE)
- Commom times 

8. [Compare Euro com Real](https://github.com/gustavogois/springcgdtest/issues/8)

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)
- Operações em Real (DONE)
- Euro/Real Duplicação
- Common Equals (DONE)
- Commom times 
- Comparar Euro com Real (DONE)
- Currency

9. [Euro / Real duplicados](https://github.com/gustavogois/springcgdtest/issues/9)

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)
- Operações em Real (DONE)
- Euro/Real Duplicação (DONE)
- Common Equals (DONE)
- Commom times 
- Comparar Euro com Real (DONE)
- Currency

10. [Currency](https://github.com/gustavogois/springcgdtest/issues/10)

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)
- Operações em Real (DONE)
- Euro/Real Duplicação (DONE)
- Common Equals (DONE)
- Commom times 
- Comparar Euro com Real (DONE)
- Currency (DONE)

10. [Commom times](https://github.com/gustavogois/springcgdtest/issues/11)

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)
- Operações em Real (DONE)
- Euro/Real Duplicação (DONE)
- Common Equals (DONE)
- Commom times (DONE)
- Comparar Euro com Real (DONE)
- Currency (DONE)

11. REOPEN [Euro / Real duplicados](https://github.com/gustavogois/springcgdtest/issues/9)

- €5 * 2 = €10 (DONE)
- €5 + 10 R$ = €7,2
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)
- Operações em Real (DONE)
- Euro/Real Duplicação (REDONE)
- Common Equals (DONE)
- Commom times (DONE)
- Comparar Euro com Real (DONE)
- Currency (DONE)

12. [€10 + R$20 = €14 - com taxa de 0.2](https://github.com/gustavogois/springcgdtest/issues/12)

- €5 * 2 = €10 (DONE)
- €10 + R$20 = €14 - com taxa de 0.2 (DONE)
- private "amount" (DONE)
- Euro side effects? (DONE)
- Money Rounding?
- Equal (DONE)
- Operações em Real (DONE)
- Euro/Real Duplicação (REDONE)
- Common Equals (DONE)
- Commom times (DONE)
- Comparar Euro com Real (DONE)
- Currency (DONE)
