# Conhecendo-a-biblia-
"Desafie seus conhecimentos bíblicos neste quiz interativo! Enfrente 20 níveis com 10 perguntas cada, de múltipla escolha, que aumentam em dificuldade. A cada acerto, receba um versículo relacionado e avance rumo ao domínio das Escrituras."
# 📖 Quiz Bíblico Interativo

Desafie seus conhecimentos bíblicos neste quiz interativo!  
Enfrente **20 níveis** com **10 perguntas** cada, de múltipla escolha, que aumentam em dificuldade.  
A cada acerto, você recebe **um versículo bíblico** relacionado à pergunta, para aprendizado e inspiração.

## 🎯 Funcionalidades
- 200 perguntas no total, divididas em 20 níveis.
- 5 alternativas por questão.
- A cada resposta correta: mensagem de acerto + versículo bíblico.
- Progresso de dificuldade conforme você avança.
- Acesso público por link, sem necessidade de cadastro.

## 🚀 Como Jogar
1. Clique no link de acesso (quando publicado).
2. Escolha a resposta correta entre as alternativas.
3. Receba feedback imediato e avance para a próxima questão.
4. Complete todos os níveis e teste sua sabedoria bíblica!

## 📂 Estrutura do Projeto
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Quiz Bíblico Interativo</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main>
    <h1>Quiz Bíblico Interativo</h1>
    <section id="quiz-container">
      <div id="question-container">
        <p id="question-text">Carregando perguntas...</p>
      </div>
      <div id="answers-container"></div>
      <div id="feedback"></div>
      <button id="next-btn" disabled>Próxima</button>
      <div id="level-info"></div>
    </section>
  </main>
  <script src="script.js"></script>
</body>
</html>
