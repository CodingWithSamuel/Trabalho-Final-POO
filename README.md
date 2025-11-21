# Trabalho-Final-POO

📘 Sistema de Pagamento de Professores & Sistema de Comissão de Vendedores
Dois Exercícios — Cada um com versão POO e versão Estrutural

Este repositório reúne dois sistemas completos, cada um implementado em duas abordagens diferentes:
programação orientada a objetos e programação estrutural (sem POO).
A ideia principal é comparar paradigmas de desenvolvimento, reforçar lógica e demonstrar domínio de conceitos essenciais de POO.# Trabalho-Final-POO1

TrabalhoFinalPOO1
│
├── Trabalho_pagamento_professores
│   ├── comPOO     → Implementação orientada a objetos
│   └── semPOO     → Implementação procedural
│
└── Trablho_comisao_vendedores
    ├── comPOO     → Implementação orientada a objetos
    └── semPOO     → Implementação procedural
    
🎥 Vídeo Explicativo

</div>

🧠 EXERCÍCIO 1 — Sistema de Pagamento de Professores

Disponível nas versões:

✔ POO (Programação Orientada a Objetos)

✔ Sem POO (Programação Estrutural)

📚 Regras de Negócio — Professores
👤 Professor Horista

R$ 85,00 por hora

Máximo de 160 horas por mês

🎓 Professor Dedicação Exclusiva

Salário fixo: R$ 8.000,00

R$ 1.500,00 por titulação

🔬 Professor Pesquisador

Salário base: R$ 5.000,00

R$ 2.000,00 por projeto ativo

🟦 Versão POO — Pagamento de Professores
✔ Estrutura de classes

Professor (classe abstrata)

ProfessorHorista

ProfessorDedicacaoExclusiva

ProfessorPesquisador

Main.java

✔ Conceitos utilizados

Herança

Polimorfismo

Sobrescrita de métodos

Encapsulamento

🟥 Versão Procedural — Sem POO

Código concentrado em um único arquivo

Fluxo baseado em switch-case

Estrutura simples e direta

Sem reutilização de código

Ótima para fixar lógica, mas pouco escalável.

🖼 Resultados — EXERCÍCIO 1
🟦 Resultado (POO)
Ana Silva - ProfessorHorista → R$ 8.500,00
Bruno Costa - ProfessorHorista → R$ 13.600,00
...

🟥 Resultado (Procedural)
[Ana Silva / HORISTA] R$ 8.500,00
[Bruno Costa / HORISTA] R$ 13.600,00
...

🧮 EXERCÍCIO 2 — Sistema de Comissão de Vendedores

Implementado em:

✔ POO (com herança e polimorfismo)

✔ Versão Estrutural (sem POO)

📚 Regras de Negócio — Vendedores
🟢 Vendedor Júnior

5% sobre as vendas

🔵 Vendedor Sênior

8% sobre as vendas

R$ 500 a cada R$ 10.000 vendidos

🟣 Gerente Comercial

Salário base: R$ 3.000

2% sobre as vendas totais da equipe

🖼 Resultados — EXERCÍCIO 2
Junior - Ana → R$ 400,00
Junior - Paulo → R$ 600,00
Senior - Marcos → R$ 1.700,00
Senior - Laura → R$ 2.840,00
Gerente - Roberto → R$ 3.560,00
---------------------------------------
Total: R$ 9.100,00

🆚 Comparativo — Programação Orientada a Objetos × Procedural
Critério	POO	Sem POO
Organização	⭐⭐⭐⭐⭐	⭐⭐
Reutilização	Alta	Baixa
Polimorfismo	✔	❌
Escalabilidade	Alta	Baixa
Manutenção	Fácil	Difícil
Evolução	Natural	Exige retrabalho
Melhor uso	Sistemas reais	Exercícios simples
▶️ Como Executar
🟦 Professores — POO
cd Trabalho_pagamento_professores/comPOO
javac *.java
java Main

🟥 Professores — Sem POO
cd Trabalho_pagamento_professores/semPOO
javac MainProcedural.java
java MainProcedural

🟦 Vendedores — POO
cd Trablho_comisao_vendedores/comPOO
javac *.java
java Main

🟥 Vendedores — Sem POO
cd Trablho_comisao_vendedores/semPOO
javac MainProcedural.java
java MainProcedural

🛠 Tecnologias Utilizadas

Java 17+

Paradigma Orientado a Objetos

Paradigma Estrutural

Herança e Polimorfismo

Coleções (List<>)

DecimalFormat para formatação monetária

📄 Licença

Material de uso livre para fins educacionais.
