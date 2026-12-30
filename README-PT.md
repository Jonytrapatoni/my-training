# My Training — PWA Android

## O que está incluído
- Aplicação web instalável (PWA), com interface adaptada a telemóvel.
- Service worker para cache dos ficheiros e funcionamento offline após primeira visita.
- Histórico local de sessões e pesagens (localStorage), com exportação/importação JSON.
- Temporizador de descanso.
- Pedido de permissão de notificações e lembrete enquanto a aplicação estiver aberta.

## Limitações importantes
1. A instalação PWA exige alojamento em HTTPS (ou localhost durante desenvolvimento).
2. O histórico fica neste navegador/dispositivo. Limpar os dados do Chrome pode apagá-lo; exporta cópias em Definições.
3. O lembrete implementado é baseado num temporizador em JavaScript e só é fiável enquanto a aplicação estiver aberta. Para notificações agendadas mesmo com a app fechada, é necessária uma implementação Android nativa ou um serviço push com backend.
4. Um widget Android verdadeiro (cartão interativo no ecrã inicial) não é suportado por uma PWA pura. O utilizador pode adicionar um ícone/atalho ao ecrã inicial. Widget nativo exige uma app Android (por exemplo, Capacitor + extensão Android/Kotlin).
5. O conteúdo de treino é uma base demonstrativa transcrita do plano; confirma e ajusta o volume semanal ao plano atualmente acordado antes de usar como prescrição.

## Publicar gratuitamente (exemplo: GitHub Pages)
1. Cria uma conta GitHub, se ainda não tiveres.
2. Cria um repositório público chamado `my-training`.
3. Carrega todos os ficheiros desta pasta, mantendo a estrutura `icons/`.
4. No repositório, abre Settings → Pages.
5. Em Build and deployment, escolhe Deploy from a branch → `main` → `/ (root)` → Save.
6. Aguarda a publicação e abre o URL HTTPS indicado pelo GitHub Pages no Chrome Android.
7. No Chrome: menu ⋮ → Instalar aplicação (ou Adicionar ao ecrã inicial).

## Teste
- Abre o URL online uma primeira vez para instalar a cache offline.
- Depois ativa o modo de avião e volta a abrir a aplicação.
- Testa uma pesagem, marca um treino, fecha e reabre.
- Exporta uma cópia JSON regularmente.

## Privacidade
Os registos de treino e peso ficam no armazenamento local do navegador. Não existe conta, sincronização na nuvem nem envio de dados para um servidor.
