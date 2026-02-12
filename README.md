# Documentação do Projeto: Sorteador de Números

Este arquivo descreve a estrutura e o funcionamento do HTML para a aplicação de sorteio aleatório.

---

## 1. Configurações Globais
O projeto está configurado em português do Brasil (`pt-br`) e utiliza:
* **Tipografia**: Fontes **Chakra Petch** (Negrito) e **Inter** (Regular e Negrito) via Google Fonts.
* **Estilos**: Vinculados através do arquivo `style.css`.
* **Script**: O arquivo `app.js` é carregado com o atributo `defer` para garantir que o DOM esteja pronto antes da execução.

---

## 2. Interface de Usuário (Campos de Entrada)
A aplicação coleta três informações principais do usuário através de IDs específicos:

| Descrição | ID do Input | Atributos |
| :--- | :--- | :--- |
| **Quantidade de números** | `quantidade` | `type="number"`, `min="1"` |
| **Intervalo inicial (De)** | `de` | `type="number"`, `min="1"` |
| **Intervalo final (Até)** | `ate` | `type="number"`, `min="1"` |

---

## 3. Controles e Ações
Existem dois botões principais que gerenciam o estado da aplicação:

1.  **Botão Sortear (`#btn-sortear`)**: 
    * Aciona a função `sortear()`.
    * Inicia o processo de geração de números aleatórios com base nos inputs.
2.  **Botão Reiniciar (`#btn-reiniciar`)**: 
    * Aciona a função `reiniciar()`.
    * Inicia com a classe `container__botao-desabilitado`, devendo ser ativado apenas após um sorteio.

---

## 4. Exibição de Resultados
Os números sorteados são exibidos dinamicamente dentro da `div` com o ID `#resultado`.
* **Texto padrão**: "Números sorteados: nenhum até agora".
* **Comportamento**: O JavaScript deve capturar este elemento para injetar a lista de números gerados.

---

## 5. Elementos Visuais
* O layout é dividido em uma área de informações/controles e uma área de imagem.
* **Imagem**: Utiliza o arquivo `./img/ia.png` com o tema de astronauta, posicionada ao lado dos campos de entrada.

---

> **Nota Técnica**: Certifique-se de que a lógica no `app.js` valide se o número em "Até" é maior que o número em "De" para evitar loops infinitos ou erros de cálculo.
<img width="1821" height="812" alt="Image" src="https://github.com/user-attachments/assets/96b205f5-6e20-4a85-b421-f595f816d157" />
