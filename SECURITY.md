# Segurança

Este é um jogo de adivinhação com retorno em áudio, feito como exercício de um curso. Esta revisão foi feita em 19/12/2026, lendo o código do repositório. Não houve auditoria de segurança independente nem teste de intrusão.

## Como o projeto funciona

- É uma página `index.html` com `app.js` e `style.css`. Não há servidor próprio, conta, banco de dados nem armazenamento no navegador.
- O número digitado fica apenas no campo da página. Ele não é enviado a nenhum endereço.
- O único recurso externo é a biblioteca de voz ResponsiveVoice, carregada de `https://code.responsivevoice.org/responsivevoice.js`.
- O texto que aparece na tela e é falado vem de mensagens fixas do jogo e da contagem de tentativas. O que a pessoa digita não entra no HTML nem na fala.

## Limitações conhecidas

- O script do ResponsiveVoice é de terceiros e é carregado sem verificação de integridade (atributo `integrity`). Se aquele endereço fosse comprometido, o código dele rodaria com os mesmos poderes da página.
- Como a voz depende desse serviço, o jogo precisa de internet para falar. Não verifiquei quais dados o serviço de voz recebe nem como os trata.
- O número secreto aparece no console do navegador (`console.log`). Em um jogo sem pontuação ou ranking, isso não é uma falha de segurança, mas quem abre o console vê a resposta.

## O que reportar

- Problema no carregamento do script externo de voz, por exemplo endereço alterado ou conteúdo inesperado.
- Falha que permita executar código inesperado a partir do que é digitado no jogo.
- Credencial ou dado pessoal publicado por engano.

## Como reportar

1. Use a opção **Security**, depois **Report a vulnerability**, nesta página do repositório. Ela mantém o relato privado entre você e a mantenedora.
2. Descreva o que acontece, como reproduzir, a versão ou o commit afetado e o impacto que você imagina. Não coloque credenciais, tokens nem dados pessoais de terceiros no relato.
3. Não abra uma issue pública com detalhes que permitam explorar o problema.

## O que esperar

Os relatos são analisados pela mantenedora, que mantém este projeto sozinha e sem prazo contratual. Se o relato envolver uma credencial ou token exposto, revogue-o você mesma antes de qualquer outra providência: remover o arquivo do histórico não desfaz a exposição.

## Versões com suporte

Apenas a versão mais recente, no branch principal, recebe correções.
