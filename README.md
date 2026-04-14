### Texto de Apoio: Aula 07 - PPSI-II

## Leitura Complementar Obrigatória: A Psicologia e o CSS dos Formulários

**1. O Desafio dos Estilos Nativos**
Historicamente, estilizar formulários tem sido uma das tarefas mais frustrantes do front-end. Cada sistema operacional (Windows, macOS, Android) e cada navegador (Chrome, Safari, Firefox) aplica um visual padrão (e quase sempre feio) para botões, caixas de seleção e campos de texto. Para assumir o controle total do design, muitas vezes precisamos "resetar" esse comportamento nativo utilizando a propriedade `appearance: none;` no CSS, dizendo ao navegador: *"Deixe que eu desenho este elemento do zero"*.

**2. A Importância do Estado `:focus`**
Quando o usuário clica ou navega via teclado (tecla TAB) para dentro de um campo, esse campo ganha o "foco". Retirar o contorno padrão (`outline: none`) sem fornecer uma alternativa visual clara é considerado um **erro gravíssimo de acessibilidade**, pois o usuário perde a noção de onde está na página. O correto é estilizar a pseudo-classe `:focus` para criar bordas destacadas, sombras (`box-shadow`) ou mudanças de cor de fundo, guiando a atenção da pessoa.

**3. Validação Visual em Tempo Real (`:valid` e `:invalid`)**
Lembra dos atributos `required`, `type="email"` e `pattern` que usamos na última aula? O CSS consegue "escutar" esses atributos! 
* A pseudo-classe **`:invalid`** é ativada automaticamente quando o dado digitado não satisfaz a regra (ex: um e-mail sem a arroba, ou uma senha muito curta). 
* A pseudo-classe **`:valid`** é ativada assim que a regra é cumprida.
Utilizar essas pseudo-classes para pintar as bordas de verde (sucesso) ou vermelho (erro) dá um feedback instantâneo ao usuário, sem precisar de nenhuma linha de JavaScript.

**4. O Placeholder Dinâmico (`:placeholder-shown`)**
O atributo `placeholder` (aquele texto fantasma dentro do campo) é útil, mas tem um problema de usabilidade: ele some assim que o usuário começa a digitar. Se a pessoa esquecer o que aquele campo pedia, ela precisa apagar tudo para ler novamente. Com a pseudo-classe `:placeholder-shown` e a técnica do *Floating Label* (Rótulo Flutuante), podemos fazer o placeholder "voar" para cima e se transformar em um rótulo permanente assim que a digitação começa.

---

## Lista de Exercícios 07: O Formulário Vivo e Reativo

Neste laboratório, vamos aplicar CSS avançado no formulário de cadastro da aula anterior. Ele deixará de ser estático e passará a conversar visualmente com o usuário.

**Atividades Práticas:**

1.  **O Guia Visual (Focus):** No seu arquivo CSS, crie uma regra para `input:focus`. Remova o outline padrão e adicione uma borda azul espessa acompanhada de uma sombra leve (`box-shadow`). Teste clicando nos campos e navegando com a tecla TAB.
2.  **Feedback de Erro e Sucesso:** * Utilize `input:invalid` para deixar a borda do campo vermelha.
    * Utilize `input:valid` para deixar a borda verde.
    * *Atenção ao detalhe:* Se você fizer apenas isso, todos os campos nascerão vermelhos (pois estão vazios e são obrigatórios). Combine com a pseudo-classe `:not(:placeholder-shown)` para que a borda vermelha só apareça **depois** que o usuário começar a digitar algo errado.
3.  **Transições Suaves:** O aparecimento das cores de erro/sucesso não deve ser seco. Adicione a propriedade `transition: all 0.3s ease;` nos inputs para que a mudança de cor e a sombra do foco apareçam de forma suave.
4.  **Estilização de Estados do Botão:** Crie estilos diferentes para o botão de envio usando `:hover` (quando o mouse passa por cima) e `:active` (o exato milissegundo em que ocorre o clique, simulando a sensação física de pressionar o botão diminuindo levemente a escala dele com `transform: scale(0.98)`).
5.  **Acessibilidade Extra:** Adicione ícones no HTML (podem ser emojis simples como ✅ e ❌) logo após os inputs. Use o CSS para revelar o ícone de sucesso apenas quando o campo vizinho for válido.

---

## Fontes de Consulta e Bibliografia Recomendada
* MEYER, E. *Smashing CSS - técnicas profissionais para um layout moderno*. Porto Alegre: Bookman, 2011. (Tópicos sobre estilização de interface).
* W3C Web Content Accessibility Guidelines (WCAG) 2.0: Diretrizes de visibilidade de foco e identificação de erros.
* MDN Web Docs: Estilizando formulários web e Pseudo-classes de validação.

