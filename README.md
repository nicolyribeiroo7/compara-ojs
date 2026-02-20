📘 README – Atividades de Comparação em JavaScript
📚 Sobre o Projeto

Este conjunto de atividades foi desenvolvido para praticar operadores de comparação na linguagem JavaScript.

O objetivo é entender como o JavaScript compara valores, quais operadores analisam apenas o valor e quais analisam também o tipo da variável.

Cada arquivo HTML demonstra um operador diferente, permitindo testar na prática como o JavaScript se comporta.

🎯 Objetivo de Aprendizagem

Ao finalizar essas atividades, você será capaz de:

Entender a diferença entre == e ===

Compreender como funciona a comparação de tipos

Utilizar operadores de desigualdade

Trabalhar com comparações numéricas

Interpretar valores booleanos (true e false)

Entender o uso do typeof

📂 Estrutura das Atividades
1️⃣ Operador == (Igualdade)

📄 Arquivo: index.html

🔎 O que ele faz:

Compara apenas o valor

Não considera o tipo da variável

Pode fazer conversão automática de tipo (coerção)

📌 Exemplo:
"5" == 5  // true

Mesmo sendo tipos diferentes (string e number), o resultado é true.

⚠️ Observação:

O operador == pode gerar comportamentos inesperados por causa da conversão automática de tipo.

2️⃣ Operador === (Igualdade Estrita)

📄 Arquivo: index1.html

🔎 O que ele faz:

Compara valor e tipo

Não realiza conversão automática

📌 Exemplo:
"5" === 5  // false

Aqui o resultado é false porque os tipos são diferentes.

✅ Boa prática:

Sempre que possível, prefira usar ===.

3️⃣ Operador != (Diferente)

📄 Arquivo: index2.html

🔎 O que ele faz:

Verifica se os valores são diferentes

Compara apenas o valor

Pode converter tipos automaticamente

📌 Exemplo:
"5" != 5  // false

Mesmo sendo tipos diferentes, o valor é considerado igual.

4️⃣ Operador !== (Estritamente Diferente)

📄 Arquivo: index3.html

🔎 O que ele faz:

Verifica se valor ou tipo são diferentes

Não faz conversão automática

📌 Exemplo:
"5" !== 5  // true

O valor pode ser igual, mas o tipo é diferente.

5️⃣ Operador > (Maior que)

📄 Arquivo: index4.html

🔎 O que ele faz:

Compara dois números

Retorna true se o primeiro for maior que o segundo

📌 Exemplo:
10 > 5  // true
🧠 Observação importante:

Nesse exercício foi usado:

Number(valor)

Para garantir que os valores sejam tratados como números.

6️⃣ Operador >= (Maior ou Igual)

📄 Arquivo: index5.html

🔎 O que ele faz:

Verifica se um número é maior ou igual ao outro

📌 Exemplo:
10 >= 10  // true
🧠 Conceitos Trabalhados

typeof

Conversão de tipo

Booleanos (true / false)

DOM (document.getElementById)

Funções em JavaScript

Eventos (onclick)

🚀 Como Executar

Abra qualquer arquivo .html

Execute no navegador

Digite valores nos campos

Clique em Comparar

Observe o resultado

💡 Conclusão

Essas atividades ajudam a entender um dos pontos mais importantes do JavaScript: comparação e tipos de dados.

Compreender bem a diferença entre:

== e ===

!= e !==

é essencial para evitar erros lógicos no desenvolvimento.
