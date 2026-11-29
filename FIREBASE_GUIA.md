# Firebase para o Clásico 3D (passo a passo)

## 0. Testar já, sem Firebase (modo local)
Enquanto o `FIREBASE_CONFIG` tiver `COLA_AQUI`, o jogo corre em **modo local**: abres o HTML com duplo clique, crias conta com **nome de utilizador + palavra-passe** e tudo fica guardado só no teu browser (localStorage). Não usa chaves, nem rede, nem alojamento. Há um botão **+5 🎫** no menu para te dares tickets de teste. Só quando quiseres contas reais e partilhadas é que fazes os passos abaixo.
O login é por **nome de utilizador** (não pede email): no Firebase usa internamente `nome@clasico3d.app`, que não é um email real.


## 1. Criar o projeto
1. Vai a https://console.firebase.google.com → **Adicionar projeto** → nome (ex.: clasico3d) → podes desligar o Google Analytics → Criar.
2. Na página do projeto, clica no ícone **</>** (Web) → dá um nome → **Registar app**.
3. Copia o objeto `firebaseConfig` que aparece (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId).
4. **Recomendado:** copia `firebase-config.example.js` para `firebase-config.js` (na mesma pasta do jogo) e cola lá as chaves; o HTML fica sem chaves. (Alternativa: editar o `FIREBASE_CONFIG` dentro do HTML.) Se o `firebase-config.js` não existir, o jogo usa o modo local.
5. Corre no PC: abre o HTML com duplo clique (precisa de internet para falar com o Firebase). Se o browser bloquear, na pasta do jogo corre `python -m http.server 8000` e abre http://localhost:8000/clasico3d_v3.html (`localhost` já está autorizado no Firebase).

## 2. Ativar o login
Build → **Authentication** → Começar → separador **Sign-in method** → **Email/palavra-passe (é o método usado, mesmo com nome de utilizador)** → Ativar → Guardar.
(Em Settings → Authorized domains tem de constar o domínio onde alojares o jogo. `localhost` já vem. Abrir o ficheiro diretamente do disco (file://) pode não funcionar; usa um servidor local ou alojamento, p.ex. `python -m http.server`.)

## 3. Criar a base de dados
Build → **Firestore Database** → Criar base de dados → modo **produção** → escolhe a região (ex.: eur3) → Ativar.

## 4. Colar as regras
Firestore → separador **Regras** → apaga tudo, cola o conteúdo do ficheiro `firestore.rules` (vai junto) → **Publicar**.
O que as regras garantem: cada jogador só lê/escreve a sua conta; só pode **gastar 1 ticket por pack** (nunca se dar tickets) e mexer em 1 carta por pack; o **país** (Portugal, com as 27 cartas iniciais) só se escolhe uma vez; cada jogo só dá **60 XP (vitória), 30 (empate) ou 15 (derrota)**, no máximo 1 jogo a cada 90 s, e os **tickets só sobem 1 por nível ganho**.

## 5. Dar tickets a um jogador
Firestore Database → Dados → coleção **users** → abre o documento do jogador (o nome e o email estão lá dentro) → edita o campo **tickets** (número) → Atualizar.
O jogo atualiza ao vivo e mostra "+N tickets recebidos".

## Estrutura de cada conta (`users/{uid}`)
`name`, `email`, `country` ("PT"), `tickets` (número), `xp` (total), `level`, `stats` (`w`, `d`, `l` = vitórias, empates, derrotas, conta geral), `lastMatch`, `cards` (mapa id da carta → cópias; as cartas da seleção têm o prefixo `por_`).

## Notas
- Sem servidor próprio, o XP e as cartas guardados pelo browser podem ser manipulados por quem saiba programar; os tickets não (as regras só deixam descontar 1).
- Uma conta sem documento (criada à mão na consola Auth) recebe um documento novo ao entrar.

## 6. Segurança: o que está exposto e o que não
- A `apiKey` do Firebase Web **não é uma chave secreta**: serve só para identificar o projeto e vai sempre visível no código de qualquer site Firebase. A proteção vem das **regras do Firestore** (passo 4) e do Auth. Não existe "secret key" neste ficheiro (o ficheiro entregue tem só `COLA_AQUI`).
- Nunca coles no HTML chaves de **conta de serviço** / Admin SDK (`private_key`, ficheiros `.json` de serviço): essas sim são secretas.
- Recomendado: Google Cloud Console → APIs e serviços → Credenciais → a chave "Browser key" → **Restrições de aplicações → Referenciadores HTTP** → só o teu domínio (e `localhost` enquanto testas). Em Authentication → Settings → **Authorized domains** deixa só o teu domínio.
- Opcional: ativa **App Check** (reCAPTCHA) para impedir que outros sites usem o teu projeto.
- Limite que não dá para eliminar sem servidor: o resultado do jogo é enviado pelo browser, por isso quem saiba programar consegue fingir vitórias (no máx. 1 a cada 90 s) ou inflacionar XP/cópias. Para ser à prova disso seria preciso Cloud Functions (plano Blaze).
