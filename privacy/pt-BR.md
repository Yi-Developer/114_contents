# Política de Privacidade

Última atualização: 12 de novembro de 2026

Esta política explica quais dados o aplicativo “114” (o Alcorão com análise palavra por palavra) trata, por quê e como você pode controlar isso. Desenvolvo e mantenho o aplicativo sozinho, por isso “eu” neste texto significa o desenvolvedor.

## Sem conta

O aplicativo funciona sem login. Marcadores, palavras salvas, o ponto e o progresso de leitura e as configurações ficam guardados apenas no seu dispositivo. Eu não os recebo.

## Login com o Google

Se você entrar com o Google, recebo seu nome, endereço de e-mail, foto de perfil e identificador da conta por meio do [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Uso esses dados para mostrar seu perfil e sincronizar seus dados entre dispositivos.

## Sincronização

Depois que você entra, o seguinte é enviado ao meu servidor ([Cloudflare](https://www.cloudflare.com/privacypolicy/)) e guardado nele: marcadores, palavras salvas, ponto e progresso de leitura, além dos seus chats com o assistente de IA e do histórico de perguntas. Assim seus dados ficam seguros e disponíveis em todos os seus dispositivos. Quando você sai da conta, seus dados são primeiro salvos no servidor e depois removidos do telefone.

## Assistente de IA (Premium)

Sua pergunta, as mensagens anteriores daquele chat, o texto do versículo ou da palavra sobre a qual você pergunta e o idioma do aplicativo são enviados ao meu servidor e de lá a um serviço de inteligência artificial para obter uma resposta. Por favor, não inclua informações pessoais nas suas perguntas. O número de perguntas por dia é contado para o limite da sua assinatura.

## Compras

As assinaturas são processadas pelo [Google Play](https://play.google.com/about/play-terms/). O [Google](https://policies.google.com/privacy) trata seus dados de pagamento; eu nunca os vejo. Meu servidor recebe do aplicativo os dados da compra (o identificador do produto e o token de compra) para verificar a assinatura junto ao Google e ativar o Premium.

## Memorização e o modo “De cor”

Na seção Memorização, seu progresso (quais suratas você está aprendendo, o modo e a porcentagem) fica guardado apenas no seu dispositivo e não é enviado ao servidor. O modo “Monte o versículo” não transmite nenhum dado.

No modo “De cor”, o aplicativo ouve você recitar uma surata de memória e a compara com o texto. Para isso é preciso o microfone: o aplicativo pede permissão na primeira vez que você ativa o modo, e o microfone funciona apenas durante a verificação. Sua voz não é salva nem enviada a mim.

- Se você baixou o modelo de reconhecimento (botão no modo “De cor”, cerca de 60 MB), a recitação é reconhecida no próprio telefone, sem internet. O modelo é o whisper-base-ar-quran da Tarteel AI (licença Apache-2.0); ele é baixado do [Hugging Face](https://huggingface.co/privacy).
- Enquanto o modelo não for baixado, é usado o reconhecimento de fala integrado do telefone (Google no Android, Apple no iPhone). Ele pode enviar áudio aos servidores da sua empresa conforme as regras dessa empresa: [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Textos e áudio baixados

- Os textos da interface, as traduções das palavras e este documento são baixados do [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) (raw.githubusercontent.com).
- O áudio dos versículos é carregado de [everyayah.com](https://everyayah.com); o áudio das suratas e a lista de recitadores vêm de [mp3quran.net](https://mp3quran.net).
- O modelo de reconhecimento do modo “De cor” vem do [Hugging Face](https://huggingface.co/privacy), somente se você o baixar.

Esses serviços veem seu endereço IP, como qualquer site que você abre. Não compartilho com eles nenhuma outra informação sobre você.

## O que eu não faço

- Não exibo anúncios nem uso identificadores de publicidade.
- Não vendo seus dados nem os compartilho para marketing.
- Não peço acesso aos seus contatos, câmera ou localização. O microfone é usado apenas no modo “De cor” e apenas com a sua permissão.

## Retenção e exclusão

Os dados no meu servidor são mantidos enquanto você tiver uma conta. Você pode excluir sua conta no perfil: seus dados no servidor (dados de sincronização, status do Premium, contadores) e a própria conta serão excluídos. Os dados guardados apenas no seu dispositivo são removidos quando você desinstala o aplicativo.

## Alterações

Se esta política mudar, a nova versão aparecerá no aplicativo e a data no topo será atualizada.

## Contato

Perguntas sobre seus dados: [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Veja também os [Termos de Uso](terms).
