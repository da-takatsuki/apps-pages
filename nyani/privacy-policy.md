---
layout: default
title: Nyani Privacy Policy
---

# Nyani Privacy Policy

Last updated: 2027-01-02

[日本語はこちら](#日本語) · [Español: salas, avisos y clasificaciones](#salas-avisos-y-clasificaciones)

Nyani is a collection of board, card and mini games with cats. It has no account and no sign-in, it shows no ads, and it does not track you. This page explains, item by item, what stays on your iPhone, what leaves it, and how long anything is kept.

Nyani is published by Daiki Takatsuki. Contact: the feedback form at https://forms.gle/GqJSQ4cF1YpSt5vx5 (choose Nyani as the app).

## The short version

- Your cat, your name and title, your game records and your settings are stored on your iPhone.
- Nyani asks the App Store whether you own Nyani Plus and which Shop items you have bought, and asks our relay server how your invitations are going (see "Invite friends, get Plus"). Starting with version 1.4, you can also choose to share play counts when playing on one phone or against a neighbor cat.
- Rooms (two phones) pass game messages through our small relay server so the two phones can reach each other. **In a room, your name is sent to the other player** after Nyani checks it against the name rules and masks inappropriate words. The relay passes it on and does not store it.
- In versions with online rankings, choosing Online shows your name, title and best score to people around the world who also chose Online in that game. Our ranking server keeps them (see "Online rankings").
- In versions with Popular on Home, Nyani may contact our relay while Home is visible to update the list (see "Popular games on Home").
- The relay keeps short-lived room records and invitation records to run the service and prevent abuse. If you opt in to sharing play counts, the relay counts how often each game is played. In builds with Play again, it also keeps a mailbox number for your iPhone so that friends can call you.
- Nyani Plus, Shop items and the treats are sold by Apple. Nyani only learns what you own.
- There is no analytics SDK, no crash-reporting SDK, no advertising and no tracking.
- For a game that raised Nyani's age rating, Nyani may ask Apple for your age range. It is used on your iPhone only, and it is not stored or sent anywhere (see "Age checks for games with a higher age rating").

## What stays on your iPhone

- The cat you chose, the name and title you set, the collar charm your cat wears, and the accessories you chose for your cat.
- Your settings for music, sound effects, vibration, music and sound effects volume, and sharing play counts. If you turn sharing on, the phone also temporarily stores counts waiting to be sent.
- Your game records. For each finished game: when it was played, which game, who you played (the other player's name and cat, or which neighbor cat) and the result. Nyani keeps the latest 5,000 games. The Records screen and the friend shown next to your cat on Home are made from these records. These detailed records stay on your phone. Opting in to play counts does not upload your game history.
- When you last opened the app, so your cat can greet you after a while away.
- Whether you own Nyani Plus, which Shop items you own and which treats you have given (a copy of what the App Store tells the app).
- Small markers so the same notice is not shown twice (for example, that you have already seen the Plus offer or a thank-you for an invitation).
- A copy of how your invitations are going: the number of friends counted and the offer codes given to you.
- The invite key (see "Invite friends, get Plus"), kept in the iPhone Keychain.
- On iOS 15 only, in 2.0.0 or later: the date and time you first installed Nyani, used to count free periods. Nyani keeps this in the iPhone Keychain.
- For online rankings: your participation number, a best score waiting to be sent with its name and title, and the names you chose to hide.
- The order of games in Popular on Home and the time of the next update.
- If you share Nyani on social media for a Kitty Ticket: whether you received the ticket and which game you used it on. Nyani keeps this in the iPhone Keychain.
- For games that raised Nyani's age rating: whether a parent's OK is needed, whether you asked, whether a parent said yes, or whether an adult acknowledged the update. Not your age or age range.

Deleting the app deletes all of this except the invite key, the Kitty Ticket record and, on iOS 15, the first install date. iOS keeps these in the Keychain. Deleting the app does not remove your name or score from online rankings.

## Optional play counts

Starting with Nyani 1.4.1, after you accept the Terms of Use and Privacy Policy, Nyani asks whether you want to share play counts if you have not already made that choice. Sharing is optional, and your previous choice is kept when you update. When a game finishes after you opt in, Nyani sends our relay the game, play mode and date it finished (Japan time). It also sends a new random value for that game so a retry counts only once. For room games, only the host’s phone sends a count, and only if the host has opted in. Play counts do not include names, device IDs, room codes or results.

We use daily totals for the past 90 days to see how often each game is played in each mode. The random value expires seven days after receipt and is removed during the next daily cleanup. Cloudflare uses the connection’s IP address to deliver requests and limit their frequency. Our play-count database does not store IP addresses. Nyani only sends play counts after you opt in. If your phone is offline, it saves pending counts until it can retry. In 1.4.1, you can stop sharing at any time under Settings → Privacy Policy → Stop sharing play counts. In 1.4.0, use the play-count switch in Settings. Stopping sharing clears pending counts. Nyani does not send your past game records.

## Online rankings

This section applies to versions of Nyani that have online rankings.

In Cat Tiles, 2048, Solitaire and Cat Bubbles, you can choose Online to compare your best score with other players. It is optional. Scores you get Offline are not sent.

- Other players see your name and title from Profile, your best score in that game and your rank. Anyone who chose Online in the same game, in any country, can see them. The name and title are the ones you had when you started playing Online. If you change your profile later, the ranking keeps the old ones until you beat your best score.
- When you play Online, Nyani sends the game, your score, your name and title, and your participation number (a number the server makes when you join) to our ranking server on Cloudflare Workers. It also sends a proof signed by Apple that your copy of Nyani came from the App Store or TestFlight. Once you have chosen Online in a game, opening its ranking also sends the game, your participation number and the proof.
- Nyani checks your name against the name rules before sending it, and the server checks it again. You can't play Online with a name that breaks the rules.
- For each game, the server keeps an ID made from the identifier in Apple's proof and a secret key (so that each person has one place), your participation number, your best score, the name and title shown with it, the time of your last request to the minute, and the number of requests in that minute (to limit abuse). If we take a name down, we also keep an ID for that person so that their name stays off that game's ranking.
- The server does not keep Apple's proof, your moves or your lower scores. Cloudflare uses your IP address to deliver requests. The ranking records do not include IP addresses.
- We keep these records for as long as the ranking runs. To delete them, open Settings in Nyani, tap "Delete ranking records" and confirm. This deletes your records from the rankings of all four games. If we took your name down, we keep the ID that keeps it off the ranking. If you play Online again, your new score appears.
- Deleting Nyani does not delete these records. Delete them in Settings before you delete Nyani. If you have already deleted Nyani, install it again with the same Apple Account and delete them in Settings. If you don't want your name and score shown, play Offline.
- Tap a name in a ranking to report it or to hide it on your iPhone. We take down names that break the rules.

## Popular games on Home

This section applies to versions of Nyani that show Popular on Home.

We also use shared play counts to rank games in Popular on Home. We count completed games over the previous seven full days in Japan, separately for the App Store and TestFlight versions. The relay returns the order of the games without showing play counts.

After you accept the terms and privacy policy, Nyani may contact our relay while Home is visible to refresh Popular, even if you decline or stop sharing play counts. The request indicates whether you use the App Store or TestFlight version. It includes no play history, player ID or device ID. Cloudflare uses your IP address to deliver the response. Nyani saves the order and the next refresh time on your phone for each version.

## Rooms (playing on two phones)

To connect two phones, Nyani uses a relay server we run on Cloudflare Workers. In 2.0.0 or later, a Daifugo or Sevens room can connect up to four phones. In that case, "the other player" below means everyone else in the room.

What passes through it while you are in a room:

- The 6-digit room number, and the room key inside the QR code or link.
- Your name, your title, the kind of cat you chose (including cats bought in the Shop), its collar charm, and the accessories it wears (hat, face accessory, charm and where the hat sits), so the other player can see them. Before your name is sent, Nyani checks it against the name rules (up to 12 characters, no links, no runs of 4 or more digits) and masks inappropriate words. If your name breaks the rules, it is not sent, and the other player sees your title instead. The other player's iPhone checks it again when it arrives.
- The game and match format (Quick or Full) the host picked, each move, and the stamps you send (stamps are fixed pictures with fixed words; there is no free-text chat).
- Whether the host owns Nyani Plus, or can open a Plus game without it (for example, with a free match), so the other player can play in that room too.
- The version numbers of the room messages and of each game's rules, so two different app versions don't start a game that would go out of step.
- The list of games your version of Nyani has, so the host only picks a game both phones can play.
- In 2.0.0 or later, the games in which you have unlocked Oni Cat, so the room can check that the other player has unlocked it too.
- When the host creates a room, the host's invite key, so that a friend who joins can be counted for the host. The relay keeps only a one-way hash of it.
- When a friend finishes their first game in a room, a DeviceCheck token from the friend's iPhone (see "Invite friends, get Plus").

What the relay keeps:

- For each room: the room number, its state, when it was created, and hashed (not readable) seat tokens and room key. If the host's app sent an invite key, the room also keeps its hash and the answers to "was this friend counted". Names and stamps are relayed without being stored. The same applies to moves except for the temporary processing in older test builds described below.
- A room nobody connects to is deleted about 10 minutes after it was created. Otherwise it is deleted within about 30 minutes after the last person disconnects.
- Your IP address is used for 1 minute to limit how often rooms can be created or joined, how often the number of seats can be changed, how often invitations can be checked, how often a friend can be counted, and how often a player can be removed from a room.
- Cloudflare, which hosts the relay, processes request data such as the time, the address requested and your IP address to deliver and protect the service, under [its own privacy policy](https://www.cloudflare.com/privacypolicy/). Any request logs we can access are kept for no more than 30 days and are used only to run the service and stop abuse.

We do not connect any of this to your name, Apple ID, email address or contact details, use it for advertising, or share it beyond the services described here.

### Play again (calling a friend)

Play again is only in internal TestFlight builds for now. App Store version 2.0.0 does not have it.

When you finish a game in a room, you and the people you played with appear in each other's Play again list. You can then call each other without sending a room number. In a three- or four-player room, this applies to everyone who finished the game.

What stays on your iPhone:

- The people in your Play again list, up to 50: their name, their cat, when you last played, and the secret your iPhone uses to call them.
- A random key that Nyani makes for this feature.
- If you choose Notify me: the names and cat pictures shown in call alerts. Nyani deletes them when you turn call alerts off or remove the person.

What the relay keeps:

- A mailbox number for your iPhone and the last day it was used. The number is calculated from the key and is not connected to your name or Apple ID.
- A mark for each person who can call you, up to 50. The marks are one-way hashes, so the relay cannot tell who they are. Removing someone from the list deletes their mark.
- If you choose Notify me: your Apple push notification token. The relay deletes it when you turn off Calls from friends or when Apple says it no longer works.
- Each call: the room number and the room key. The relay deletes them after 10 minutes, when the call is canceled or when you join the room. For about a minute, it also keeps the time of the last alert so that one person cannot send alerts back to back.

If you do not use Nyani for 180 days, the relay deletes all of this. The same applies if you delete the app. The relay does not keep names, cats or moves for this feature. Your IP address is used for 1 minute to limit how often calls can be made.

When a friend calls while Nyani is closed, the relay sends your token, the name of a fixed message and the caller's mark to Apple's push service. It does not send names or room numbers. Your iPhone adds the friend's name and cat to the alert.

You can turn call alerts off at any time under Settings → Notifications → Calls from friends. To stop someone from calling you, tap the … button next to Play again and remove them. We do not tell them.

### Older test builds and room alerts

App Store version 1.8.0 does not have room alerts. Some earlier test builds included a card game that is absent from the App Store versions of 1.8.0 and 2.0.0. In those test builds, both players must agree before our relay deals the cards in a two-player room. It temporarily holds the deck, both hands, actions and scores in memory to run the game and allow reconnection. Each phone gets its own cards and public information, including community cards, revealed hands and scores. It does not get the other player’s hidden cards or the undealt deck.

The relay clears the table when a player leaves or is removed. The usual timeouts are 90 seconds for a pending offer, a disconnection or a rematch, and five minutes without progress while both players are connected in a match. We do not keep the table as a game history on the server. You can play without a room.

In the App Store version of 2.0.0, room alerts are local to your iPhone. Nyani does not register a push destination with the relay. The following applies only to internal TestFlight builds with push alerts enabled.

If you choose Room arrivals, confirm that you want notifications and allow them in iOS, leaving Nyani in the background while waiting as the host of a two-player room sends the room code, host credential, sequence number, Apple push notification token and language (English or Japanese) to our Cloudflare relay over HTTPS. When the other player connects, the relay sends the token and a fixed alert, sound setting and room-entry marker to Apple’s push service. The alert contains no names, room codes or cards.

The relay keeps the destination with the waiting connection for one alert within ten minutes of room creation. After an unexpected disconnect it can remain usable in memory for up to 60 seconds within that window. The relay clears it on use, successful cancellation, host reconnection or room cleanup. Expired entries are unusable and may be cleared on the next room event. For Room arrivals, we do not keep a separate notification database or retry failed deliveries.

Turn off Room arrivals in Nyani under Settings → Notifications or disable Nyani notifications in iOS. Returning to the app or leaving the room requests cancellation. Delivery and cancellation can fail. Alerts already sent to Apple cannot be recalled.

## Invite friends, get Plus

Nyani gives Plus for free when friends join you. Your iPhone makes a random number for invitations (the invite key). It sends the key to the relay server to read your progress when you open the app, when you open your profile, the invite screen or the reward screen, and when a friend is counted in your room. It is also sent when you create a room. It is sent even if you have never invited anyone.

What the relay server stores, once at least one friend has been counted for you (until then, it stores nothing about your invitations):

- A one-way hash of the invite key. The key itself is not stored.
- The number of friends counted.
- The offer codes (for the App Store) given to you, and the dates they expire.
- The times those records were made and updated.

What the relay server does not store:

- Names, titles, cats, moves or boards.
- A friend's device identifier, or Apple's DeviceCheck token. The token is only passed to Apple.
- Contacts, email addresses or location.

How counting works: a friend counts as one when they finish a game in your room, as long as their iPhone has never been counted before and has never finished a game as the host of a room. Each device is counted only once. To avoid counting the same device twice, Nyani uses Apple's DeviceCheck. DeviceCheck keeps two bits per device on Apple's side, and Nyani uses one of them to remember only that this device was counted. Nyani's server holds no identifier of your friend's device. Deleting and reinstalling the app does not make that device count again. Friends are not counted in test builds (TestFlight).

How long it is kept: offer codes in our stock are deleted 30 days after they expire, including the stock entry for a code given to you. Your invitation record (the key's hash, the count, the codes given to you and their expiry dates, and the times made and updated) is not deleted automatically for now, so that past thank-yous can still be shown. The invite key stays in your iPhone's Keychain even after you delete the app, and it does not move to another device. The relay server does not connect your invitation record to a name or an Apple ID.

Redeeming a code happens on Apple's screen, and Apple handles the purchase.

## Camera

The camera is used only to scan a room's QR code. Nothing is recorded or sent.

## Photos

When you share a result card and choose Save Image, iOS asks for permission to add a photo. Nyani can only add the image you chose to save. It never reads your photos.

## Sharing a result card

You can share the result card after any game, including a game in a room. The image is made on your iPhone. It shows both cats, the winner's name, the score and, when there is one, your record against the other player with their name (in a room, the name shown after the name check). It goes only to the app you pick in the share sheet.

## Nyani Plus, Shop items and treats (in-app purchases)

Purchases are handled by Apple. Nyani never sees your payment details. It only learns from Apple whether you own Nyani Plus, which Shop items you own and which treats you have given.

## No third parties in the app

Nyani uses its own servers for optional play counts, Popular and online rankings. It contains no third-party analytics SDK and no advertising, crash-reporting or tracking code.

## If you contact us

The feedback form is a Google Form. It does not ask for your name or email address. If you open it from Settings in Nyani, the app's name and version and your iOS version are already filled in, so we can tell which app and version a report is about. You can see and change them before you send. What you write is stored in Google Forms and used only to fix problems and improve the app. We delete it when it is no longer needed for that. To ask us to delete something you sent, send the form again and describe the message. See [Google's privacy policy](https://policies.google.com/privacy).

If you report a player from a room, the form opens with the room number, that player's name (or title, if no name was shown), their cat and the time already filled in, so we can look into it. Your own name is not included. You can see and change it before you send. We use reports only to deal with abuse, and delete them when they are no longer needed for that.

If you report a name from a ranking, the form opens with the game, rank, name, title, score and time already filled in. You can see and change it before you send. We use and delete these reports in the same way as reports from a room.

## What Apple tells us

Apple gives developers aggregated reports, such as downloads, and crash reports from people who chose to share them with developers in their iPhone settings. These do not identify you to us.

## Your choices

You can play without rooms. Sharing play counts is optional for every play mode. In 1.4.1, you can stop sharing at any time under Settings → Privacy Policy → Stop sharing play counts. In 1.4.0, use the play-count switch in Settings. If you don't want your name shown in a room, change it on your profile before you join. If you don't want your name and best score shown in a ranking, play Offline. To delete ranking records, open Settings and tap "Delete ranking records". Deleting the app removes everything stored on your iPhone except the invite key, the Kitty Ticket record and, on iOS 15, the first install date, which stay in the Keychain. Deleting the app does not remove your name or score from online rankings.

## Age checks for games with a higher age rating

Laws in some places, such as some U.S. states, require apps to check a user's age category, and to get a parent's consent before a minor uses a significant change to the app. Nyani asks Apple, through Apple's Declared Age Range feature, whether these rules apply to you. It asks when the app starts and when you start a game that raised Nyani's App Store age rating. If the rules apply, Nyani asks Apple for your age range when you start such a game. Apple shows its own screen, and you choose whether to share.

Nyani asks with one age boundary, 18. Depending on where you live, Apple may answer with a narrower range. Nyani turns the answer into "under 18" or "18 or older" on your iPhone and uses it only to decide whether that game needs a parent's OK. Nyani does not store your age range, does not send it to our relay server or anyone else, and does not use it for anything else.

In older test builds, the card game described above had a separate age check. Minors who needed parental consent could not play it. The app could not request that consent or use permission granted for another game.

For games that require a parent’s OK, you can ask a parent in your Family Sharing group through Apple's PermissionKit. Apple delivers the request and the parent's answer. On newer iOS versions, a parent can also say yes on your iPhone with their Screen Time passcode. If you are an adult and the rules require it, Apple shows a screen about the update once.

For those games, Nyani keeps only a small record on your iPhone of where this stands (a parent's OK is needed, you asked, a parent said yes, or an adult acknowledged the update). Deleting the app deletes it. Games without age restrictions do not use these checks.

## Children

Nyani does not ask anyone, including children, for a real name, email address, phone number or location. The name you enter is a nickname kept on your iPhone; in a room it is shown to the other player after the name check, and the relay does not store it. If you choose Online in a ranked game, other players see the nickname with your title and best score, and our ranking server keeps it. The relay uses the one-way hash of the invite key for invitations and keeps the short-lived room records described above. If play counts are turned on, the relay also temporarily keeps a random value for each reported game. This value does not identify a child or their device.

## Changes to this policy

If this policy changes, we will update this page and the date at the top.

## Contact

The feedback form at https://forms.gle/GqJSQ4cF1YpSt5vx5 (choose Nyani as the app).

---

## Salas, avisos y clasificaciones

Algunas versiones de prueba anteriores incluían un juego de cartas con una verificación de edad independiente. Los menores que necesitaban permiso de sus padres no podían jugar. La app no podía solicitar ese permiso ni usar el de otro juego.

La versión 1.8.0 del App Store no incluye avisos de entrada. El juego de cartas mencionado no se incluye en las versiones 1.8.0 ni 2.0.0 del App Store. En esas versiones de prueba, cuando ambos jugadores aceptan, nuestro servidor en Cloudflare reparte las cartas. Durante la partida guarda en memoria la baraja, ambas manos, las jugadas y la puntuación para gestionar el juego y permitir la reconexión. Cada celular recibe sus cartas y los datos públicos, como las cartas comunitarias, las manos reveladas y la puntuación. No recibe las cartas ocultas del rival ni las que faltan por repartir.

La mesa se borra si alguien sale o es expulsado. El plazo habitual es de 90 segundos para aceptar una propuesta, reconectarse o iniciar la revancha, o de cinco minutos sin avanzar si ambos siguen conectados durante la partida. El servidor no guarda la mesa como historial. También puedes jugar sin usar una sala.

En la versión 2.0.0 del App Store, los avisos de entrada son locales y no se registra un destino de notificación en el servidor. Lo siguiente solo aplica a las pruebas internas de TestFlight con notificaciones push.

Si eliges Room arrivals, confirmas la recepción y das permiso en iOS, al dejar la app en segundo plano mientras esperas como anfitrión de una sala para dos, enviamos por HTTPS al servidor el código de sala, la credencial del anfitrión, un número de secuencia, el token de notificaciones de Apple y el idioma (inglés o japonés). Cuando la otra persona se conecta, el servidor envía al servicio de Apple el token, un mensaje fijo, la opción de sonido y un indicador de entrada. El aviso no incluye nombres, códigos ni cartas.

El destino se conserva con la conexión para un solo aviso durante los primeros diez minutos desde que se crea la sala. Si se pierde la conexión, puede seguir disponible en memoria hasta 60 segundos dentro de ese plazo. Se borra al usarlo, confirmar la cancelación, reconectarse el anfitrión o limpiar la sala. Una vez vencido, ya no se usa y puede borrarse en el siguiente evento. Para los avisos de entrada, no guardamos una base de datos ni reintentamos el envío.

Puedes desactivar Room arrivals en Settings → Notifications o apagar las notificaciones de Nyani en iOS. Al volver a la app o salir de la sala se solicita la cancelación. El envío o la cancelación pueden fallar y no se pueden retirar avisos ya enviados a Apple.

### Play again: llamar a una amistad

Por ahora, Play again solo está en las pruebas internas de TestFlight. La versión 2.0.0 del App Store no lo incluye.

Al terminar una partida en una sala, tú y las personas con quienes jugaste aparecen en la lista Play again de cada quien. Así pueden llamarse sin enviar un número de sala.

En tu iPhone se guardan hasta 50 personas de esa lista, con su nombre, su gato, la fecha de la última partida y la clave para llamarlas. También se guarda una clave aleatoria creada por Nyani y, si eliges Notify me, los nombres y las imágenes de gatos que aparecen en los avisos.

El servidor guarda un número de buzón para tu iPhone y el último día de uso. Guarda además una marca irreversible por cada persona que puede llamarte, hasta 50. Si eliges Notify me, conserva tu token de notificaciones de Apple hasta que desactives Calls from friends o Apple indique que ya no sirve. El número y la clave de la sala de cada llamada se borran después de 10 minutos, al cancelarla o al entrar en la sala. Si no usas Nyani durante 180 días, se borra todo. El servidor no guarda nombres, gatos ni jugadas para esta función.

Si alguien te llama con Nyani cerrada, el servidor envía al servicio de Apple tu token, el nombre de un mensaje fijo y la marca de quien llama. No envía nombres ni números de sala. Tu iPhone añade el nombre y el gato al aviso.

Puedes desactivar los avisos en Settings → Notifications → Calls from friends. Para que alguien deje de llamarte, toca el botón … junto a Play again y quítalo de la lista.

### Clasificaciones en línea

En las versiones de Nyani con clasificaciones en línea, Cat Tiles, 2048, Solitaire y Cat Bubbles te permiten elegir Online para comparar tu mejor puntuación con la de otras personas. Es opcional. Las puntuaciones que consigues en Offline no se envían.

Quienes eligen Online en el mismo juego, desde cualquier país, pueden ver tu nombre, tu título, tu mejor puntuación y tu posición. El nombre y el título son los que tenías al empezar a jugar en Online y no cambian hasta que superas tu mejor puntuación.

Al jugar en Online, Nyani envía a nuestro servidor en Cloudflare el juego, la puntuación, el nombre, el título, un número de participación y una prueba firmada por Apple de que tu copia procede del App Store o de TestFlight. Después de elegir Online en un juego, al abrir su clasificación también se envían el juego, el número de participación y la prueba.

Por cada juego, el servidor guarda un identificador creado con esa prueba y una clave secreta, el número de participación, la mejor puntuación con su nombre y título, la hora de la última solicitud (con precisión de minutos) y el número de solicitudes en ese minuto para evitar abusos. Si retiramos un nombre, también guardamos un identificador de esa persona para que su nombre no vuelva a aparecer en esa clasificación. No guarda la prueba de Apple, tus jugadas ni las puntuaciones más bajas. Los registros de la clasificación no incluyen direcciones IP.

Los datos se conservan mientras exista la clasificación. Para eliminarlos, abre Settings en Nyani, toca Delete ranking records y confirma. Se borran tus registros de las clasificaciones de los cuatro juegos. Si retiramos tu nombre, conservamos el identificador que evita que vuelva a aparecer. Borrar la app no elimina los datos. Si ya la borraste, instálala de nuevo con la misma Cuenta de Apple y elimínalos en Settings. Si no quieres que aparezcan, juega en Offline. Toca un nombre en la clasificación para denunciarlo u ocultarlo en tu iPhone.

### Juegos populares en la pantalla de inicio

En las versiones que muestran los juegos populares en la pantalla de inicio, también usamos los recuentos compartidos para ordenarlos. Contamos las partidas terminadas en los siete días completos anteriores según la hora de Japón, por separado para las versiones de App Store y TestFlight. El servidor devuelve el orden de los juegos sin publicar las cifras.

Después de aceptar las condiciones y la política de privacidad, Nyani puede conectarse a nuestro servidor mientras se muestra la pantalla de inicio para actualizar el orden, incluso si decides no compartir los recuentos o dejas de hacerlo. La solicitud indica si usas la versión de App Store o TestFlight. No incluye tu historial de juego ni identificadores de jugador o dispositivo. Cloudflare usa tu dirección IP para entregar la respuesta. Nyani guarda en tu teléfono el orden y la hora de la próxima actualización por separado para cada versión.

## 日本語

最終更新日: 2027-01-02

Nyani は、猫と遊ぶボードゲーム、カードゲーム、ミニゲームを集めたアプリです。アカウントもサインインもなく、広告もトラッキングもありません。何が iPhone の中に残り、何が外へ出て、どのくらいの期間残るのかを、項目ごとに書きます。

Nyani の提供者は Daiki Takatsuki です。連絡先: フォーム https://forms.gle/GqJSQ4cF1YpSt5vx5 （アプリは Nyani を選んでください）

### 要約

- 選んだ猫、名前と二つ名、対局の成績、設定は、iPhone の中に置きます。
- Nyani は、App Store に Nyani Plus とストアの品を持っているかを確かめ、私たちの中継サーバーに招待の進み具合を問い合わせます（「友だちを誘って Plus」を見てください）。1.4 からは、1 台で遊ぶときも近所の猫（コンピューター）と遊ぶときも、任意で対局数の集計に協力できます。
- 部屋（2 台で遊ぶ）では、2 台がつながるために、私たちの小さな中継サーバーを通して対局の文を受け渡します。**部屋では、あなたの名前を相手に送ります。** 送る前に名前の決まりに通し、不適切な語は伏せ字にします。中継は名前を相手に届け、保存しません。
- オンラインのランキングがある版で「オンライン」を選ぶと、名前、二つ名、最高点が、同じゲームで「オンライン」を選んだ世界中の人に見えます。これらは私たちのランキングのサーバーに残ります（「オンラインのランキング」を見てください）。
- ホームに「人気」が出る版では、その並びを更新するため、ホームの表示中に私たちの中継に接続することがあります（「ホームの人気のゲーム」を見てください）。
- 中継には、サービスの運用と悪用の防止に使う短い期間の部屋の記録と、招待の記録が残ります。対局数の集計への協力を選ぶと、中継でゲームごとに遊ばれた回数を数えます。「また遊ぶ」があるバージョンでは、友だちが呼べるように、あなたの iPhone の受け取り口の番号も残ります。
- Nyani Plus、ストアの品、応援のおやつを販売するのは Apple です。Nyani が知るのは、何を持っているかだけです。
- 分析・クラッシュ報告・広告・トラッキングのための SDK は入っていません。
- Nyani の年齢区分を上げたゲームでは、Apple に年齢の範囲を尋ねることがあります。答えは iPhone の中だけで使い、保存も送信もしません（「年齢区分を上げたゲームでの年齢の確認」を見てください）。

### iPhone の中に置くもの

- 選んだ猫、決めた名前と二つ名、猫が着けている首輪のチャーム、猫に着せた小物。
- BGM、効果音、振動、BGM と効果音の音量と、対局数の集計に協力するかどうかの設定。協力を選ぶと、送信待ちの局も一時保存します。
- 対局の成績。終わった 1 局ごとに、遊んだ日時、ゲーム、相手（相手の名前と猫、または近所のどの猫か）、勝敗を残します。残すのは新しいほうから 5,000 局までです。成績の画面と、ホームで猫の隣に出る友だちは、この成績から作ります。この詳しい成績は iPhone に残ります。集計に協力しても、成績をさかのぼって送ることはありません。
- 最後にアプリを開いた時刻（しばらくぶりに開いたとき、猫があいさつするため）。
- Nyani Plus を持っているか、どのストアの品を持っているか、どの応援のおやつを差し入れたか（App Store がアプリに伝えた内容の写し）。
- 同じ知らせを 2 度出さないための小さな印（Plus の案内や、招待のお礼をもう見たか、など）。
- 招待の進み具合の写し（数えた友だちの人数と、あなたに渡されたオファーコード）。
- 招待の鍵（「友だちを誘って Plus」を見てください）。iPhone のキーチェーンに置きます。
- 2.0.0 以降の iOS 15 だけ: Nyani を初めてインストールした日時（無料期間を数えるため）。iPhone のキーチェーンに置きます。
- オンラインのランキングの参加番号、送信を待っている最高点とその名前・二つ名、隠すことにした名前。
- ホームの「人気」の並びと、次に更新する時刻。
- Nyani を SNS で紹介するともらえる、にゃんこチケットの記録（受け取ったか、どのゲームに使ったか）。iPhone のキーチェーンに置きます。
- Nyani の年齢区分を上げたゲームについて、おうちの人の OK が要るか、頼んだか、おうちの人が認めたか、大人が変更の知らせを確かめたか。年齢や年齢の範囲は置きません。

アプリを削除すると、キーチェーンにある招待の鍵、にゃんこチケットの記録、iOS 15 での初回インストールの日時のほかは、すべて消えます。これらは iOS がキーチェーンに残します。ランキングに出した名前と得点は、アプリを削除しても消えません。

### 任意の対局数集計

Nyani 1.4.1 からは、利用規約とプライバシーポリシーへの同意後、集計への協力をまだ選んでいない方に、協力するかどうかをお尋ねします。協力は任意で、以前選んだ設定は引き継がれます。「協力する」を選ぶと、その後に決着した局について、ゲームの種類、遊び方、決着した日（日本時間）を私たちの中継サーバーに送ります。同じ局を再送したときに一度だけ数えるため、局ごとに作る乱数も送ります。部屋で遊ぶ場合は、協力を選んだ部屋主の端末から送ります。この集計に名前、端末 ID、部屋番号、勝敗は含めません。

ゲームごとにどの遊び方で何局遊ばれたかを知るため、直近 90 日分の日別件数を集計します。乱数は受信から 7 日で期限が切れ、その後の日次処理で消します。Cloudflare は通信と送信回数の制限に IP アドレスを使います。対局数の台帳に IP アドレスは保存しません。協力を選ぶまで、集計用のデータは送られません。通信できないときは端末に一時保存します。1.4.1 では「設定 → プライバシーポリシー → 集計への協力を停止」からいつでも停止できます。1.4.0 では設定の「遊ばれ方の集計に協力する」を切り替えます。協力を停止すると送信待ちの局を消します。過去の成績をさかのぼって送ることはありません。

### オンラインのランキング

オンラインのランキングがある版の Nyani についての説明です。

ねこタイル、2048、ソリティア、ねこしゃぼんでは、「オンライン」を選ぶと、ほかの人と最高点を競えます。選ぶかどうかは自由です。「オフライン」で遊んだ得点は送りません。

- ほかの人に見えるのは、プロフィールの名前と二つ名、そのゲームの最高点、順位です。同じゲームで「オンライン」を選んだ人なら、どの国の人でも見られます。名前と二つ名は「オンライン」で遊び始めたときのもので、あとでプロフィールを変えても、最高点を更新するまで変わりません。
- 「オンライン」で遊ぶと、ゲームの種類、得点、名前と二つ名、参加番号（参加したときにサーバーが作る番号）を、私たちが Cloudflare Workers で動かしているランキングのサーバーに送ります。App Store か TestFlight から入れた Nyani であることを示す、Apple の署名付きの証明も送ります。一度「オンライン」を選んだゲームでは、ランキングを開いたときにも、ゲームの種類、参加番号、証明を送ります。
- 名前は送る前に名前の決まりに通し、サーバーでももう一度確かめます。決まりに外れる名前では「オンライン」で遊べません。
- サーバーには、ゲームごとに、Apple の証明に入っている識別子と秘密の鍵から作った ID（1 人の順位を 1 つにするため）、参加番号、最高点、一緒に出す名前と二つ名、最後に通信した時刻（分まで）、その 1 分間の通信の回数（悪用を防ぐため）を残します。私たちが名前を外した人については、その後もランキングに名前を出さないための ID も残します。
- Apple の証明、1 手ずつの手、最高点より低い得点は残しません。Cloudflare は通信を届けるために IP アドレスを使いますが、ランキングの記録に IP アドレスは保存しません。
- 記録は、ランキングを続けているあいだ残します。消すには、Nyani の「設定」にある「ランキングの記録を削除」を押し、確認の窓で「削除する」を押してください。4 つのゲームのランキングから、あなたの記録がすべて消えます。私たちが名前を外した人については、名前を出さないための ID だけが残ります。もう一度「オンライン」で遊ぶと、新しい得点が載ります。
- アプリを削除しても、ランキングの記録は消えません。アプリを削除する前に「設定」から消してください。もうアプリを削除してしまったときは、同じ Apple アカウントで入れ直すと「設定」から消せます。名前と得点を出したくないときは「オフライン」で遊んでください。
- ランキングで名前を押すと、その名前を通報するか、自分の iPhone で隠すかを選べます。決まりに外れる名前は、私たちがランキングから外します。

### ホームの人気のゲーム

ホームに「人気」が出る版の Nyani についての説明です。

集計にご協力いただいた対局数は「人気」の並びにも使います。日本時間の昨日までの 7 日間に決着した対局を、App Store 公開版と TestFlight 版で分けて数えます。中継はゲームの並びを返し、対局数は公開しません。

規約とプライバシーポリシーに同意したあと、ホームの表示中に「人気」を更新するため中継に接続することがあります。集計への協力を断った場合や停止した場合も同じです。この問い合わせでは公開版か TestFlight 版かを伝えます。プレイ履歴、プレイヤー ID、端末 ID は送りません。Cloudflare は応答を届けるために接続元の IP アドレスを使います。受け取った並びと次の更新時刻は配布元ごとに端末に保存します。

### 部屋（2 台で遊ぶ）

2 台をつなぐために、私たちが Cloudflare Workers で動かしている中継サーバーを使います。2.0.0 以降の大富豪と七並べの部屋では、4 台までつなげます。そのとき、下で「相手」と書いたものは、部屋にいるほかの全員を指します。

部屋にいるあいだに通るもの:

- 6 桁の部屋の番号と、QR コードやリンクに入っている部屋の鍵。
- 相手に見せるための、名前、二つ名、選んだ猫の種類（ストアで買った猫を含みます）、首輪のチャーム、猫が身に着けている小物（帽子、顔まわりの小物、チャームと、帽子の位置）。名前は、送る前に名前の決まり（12 文字まで、リンクを含まない、4 桁以上の数字が並ばない）に通し、不適切な語を伏せ字にします。決まりに外れる名前は送らず、相手には二つ名が見えます。受けた相手の iPhone でも、もう一度同じ決まりに通します。
- 部屋主が選んだゲームと対戦形式（サクッとか本格か）、1 手ずつの手、送ったスタンプ（スタンプは決まった絵と決まった言葉だけで、自由に書くチャットはありません）。
- 部屋主が Nyani Plus を持っているか、はじめの 1 局無料などで Plus がなくても開ける Plus のゲームがあるか（その部屋で相手も遊べるようにするため）。
- 部屋の文の形の版と、ゲームの決まりの版（版の違う 2 台で対局がずれないようにするため）。
- あなたの版の Nyani で遊べるゲームの一覧（部屋主が、2 台とも遊べるゲームだけを選べるようにするため）。
- 2.0.0 以降では、鬼ねこを解放したゲームの一覧（相手も解放しているかを部屋で確かめるため）。
- 部屋を作るときに送る、部屋主の招待の鍵（入ってきた友だちを部屋主の招待として数えるため）。中継は、元に戻せない形（ハッシュ）にして持ちます。
- 友だちが部屋で初めての 1 局を終えたときに送る、友だちの iPhone の DeviceCheck の token（「友だちを誘って Plus」を見てください）。

中継が持つもの:

- 部屋ごとに、部屋の番号・状態・作った時刻と、席の札と部屋の鍵のハッシュ（元に戻せない形）。部屋主のアプリが招待の鍵を送ったときは、そのハッシュと、友だちを数えたかどうかの答えも持ちます。名前とスタンプは受け渡すだけで、保存しません。対局の手も、下記の旧テスト版での一時処理を除いて保存しません。
- 誰もつながらなかった部屋は、作ってから約 10 分で消えます。それ以外の部屋は、最後の人が切れてから約 30 分以内に消えます。
- IP アドレスは、部屋を作る・入る回数、部屋の人数を変える回数、招待を問い合わせる回数、友だちを数える回数、部屋から相手を退出させる回数を制限するために、1 分間だけ使います。
- 中継を動かしている Cloudflare は、サービスを届けて守るために、時刻・宛先・IP アドレスなどのリクエストの情報を、[Cloudflare 自身のプライバシーポリシー](https://www.cloudflare.com/ja-jp/privacypolicy/) に沿って扱います。私たちが見られるリクエストの記録は 30 日以内とし、サービスを動かすことと悪用を止めることにだけ使います。

これらを、あなたの名前・Apple ID・メールアドレス・連絡先と結びつけたり、広告に使ったり、ここで説明するサービス以外に渡したりすることはありません。

#### また遊ぶ（友だちを呼ぶ）

「また遊ぶ」は、いまは TestFlight 内部テスト版にだけあります。App Store 版 2.0.0 にはありません。

部屋で 1 局を終えると、いっしょに遊んだ人がおたがいの「また遊ぶ」に並び、部屋の番号を送らなくても呼べるようになります。3〜4 人の部屋では、1 局を終えた全員が並びます。

iPhone の中に置くもの:

- 「また遊ぶ」に並ぶ人（50 人まで）の名前、猫の姿、最後に遊んだ日時、その人を呼ぶための合言葉。
- この機能のために Nyani が作る、乱数の鍵。
- 「知らせて」を選んだ場合は、通知に出す友だちの名前と猫の絵。設定で通知を切るか、その人を一覧からはずすと消えます。

中継に残るもの:

- あなたの iPhone の受け取り口の番号と、最後に使った日。番号は上の鍵から計算したもので、名前や Apple ID とは結びつきません。
- あなたを呼べる人の印（50 人まで）。元に戻せない形（ハッシュ）なので、中継にはだれのことか分かりません。一覧からはずすと消えます。
- 「知らせて」を選んだ場合は、Apple の通知先を示す端末トークン。設定の「友だちからの呼び出し」を切ったときと、もう届かないと Apple から知らされたときに消えます。
- 呼び出しごとの、部屋の番号と部屋の鍵。10 分たったとき、呼び出しを取り消したとき、部屋に入ったときに消えます。同じ人からの通知が続かないように、最後に通知した時刻も 1 分ほど残します。

Nyani を 180 日間使わなければ、これらはすべて消えます。アプリを削除した場合も同じです。この機能のために、名前、猫、対局の手を中継に残すことはありません。IP アドレスは呼び出しの回数を制限するために 1 分間だけ使います。

Nyani を閉じているときに呼ばれると、中継は Apple の通知サービスに、端末トークン、決まった文の名前、呼んだ人の印を送ります。名前と部屋の番号は送りません。通知に出る友だちの名前と猫の絵は、あなたの iPhone の中で入れます。

通知は Nyani の「設定」→「通知」→「友だちからの呼び出し」でいつでも切れます。「また遊ぶ」の横の「…」から人をはずすと、その人からの呼び出しは届かなくなります。はずしたことは相手に知らせません。

#### 旧テスト版の処理と入室通知

App Store 版 1.8.0 には入室通知がありません。以前の一部のテスト版には、App Store 版 1.8.0 と 2.0.0 には含まれないカードゲームがありました。このゲームの 2 人部屋では、両者が同意すると、中継が札を配ります。試合を進め、再接続できるように、山札、双方の手札、操作、持ち点をメモリに一時的に置きます。各端末には本人の手札と、場の札、公開された手札、持ち点などの公開情報を送ります。相手の伏せ札と未配布の札は送りません。

退室や参加者の退出処理で卓を消します。提案中、切断後、再戦待ちは約 90 秒、両者が接続中の対戦では進行がないまま約 5 分で卓を閉じます。卓を対戦履歴として中継に保存しません。部屋を使わずに遊ぶこともできます。

App Store 版 2.0.0 では、入室通知は iPhone 内で行い、中継に通知先を登録しません。以下はプッシュ通知を有効にした TestFlight 内部テスト版だけの説明です。

「部屋への入室」を選んで受信を確定し、iPhone で通知を許可した場合、2 人部屋を作って相手を待っている間にアプリを離れると、部屋番号、部屋主の席を確認する札、送信順、Apple の通知先を示す端末トークン、通知の言語（日本語か英語）を、Cloudflare 上の中継に暗号化して送ります。相手が接続すると、中継から Apple の通知サービスに通知先と定型文、音の指定、入室を示す印を送ります。通知に名前、部屋番号、手札は入りません。

通知先は待機中の接続に紐づけ、部屋を作ってから最長 10 分間、1 回だけ使います。突然切断された場合も、この期限内で最長 60 秒、メモリ上の通知先を使えることがあります。送信開始、解除の受付、部屋主の再接続、部屋の整理時に登録を消します。期限切れの登録は使わず、次の入室や整理時に消すことがあります。入室の通知では、通知先を別の台帳に残したり、送信に失敗した通知を再送したりしません。

Nyani の「設定」→「通知」→「部屋への入室」、または iPhone の通知設定で停止できます。アプリに戻ったときや退室時にも解除を依頼します。通信状態によっては通知や解除が届かず、すでに Apple に渡った通知は取り消せません。

### 友だちを誘って Plus

Nyani には、友だちを誘うと Plus が無料になる仕組みがあります。あなたの iPhone は、招待用の乱数（招待の鍵）を作ります。招待の進み具合を読むため、アプリを開いたとき、プロフィール・招待の画面・お礼の画面を開いたとき、部屋で友だちが数えられたときに、この鍵を中継サーバーへ送ります。部屋を作るときにも送ります。誰も誘ったことがなくても送ります。

友だちが 1 人でも数えられると、中継サーバーに次のものを置きます（それまでは、招待について何も置きません）。

- 招待の鍵を元に戻せない形にした値（ハッシュ）。鍵そのものは置きません。
- 数えた友だちの人数。
- あなたに渡したオファーコード（App Store で使うコード）と、その使える期限。
- 上の記録を作った時刻と、更新した時刻。

中継サーバーに置かないもの:

- 名前、二つ名、猫、手や盤面。
- 友だちの端末の識別子や、Apple の DeviceCheck の token。token は Apple に渡すだけです。
- 連絡先、メールアドレス、位置情報。

数え方: 友だちがあなたの部屋で 1 局を最後まで遊ぶと、1 人と数えます。ただし、その友だちの iPhone が、前に数えられたことがなく、部屋主として 1 局を終えたこともない場合に限ります。同じ端末は 1 回しか数えません。同じ端末を 2 度数えないために、Apple の DeviceCheck を使います。DeviceCheck では、Apple が端末ごとに 2 つの印を持ちます。Nyani はそのうち 1 つを使い、この端末を数えたかどうかだけを覚えます。Nyani のサーバーは、友だちの端末を見分ける識別子を持ちません。アプリを消して入れ直しても、その端末は二度と数えません。テスト用の版（TestFlight）では、友だちを数えません。

消す時期: 在庫のオファーコードは、期限から 30 日たつと消します（あなたに渡したコードの在庫の行も含みます）。招待の記録（鍵のハッシュ、人数、あなたに渡したコードとその期限、作った・更新した時刻）は、前に届いたお礼を画面に出せるよう、今のところ自動では消しません。招待の鍵は、アプリを消しても iPhone のキーチェーンに残り、別の端末には移りません。中継サーバーは、招待の記録を名前や Apple ID と結び付けません。

コードの引き換えは Apple の画面で行い、購入の処理は Apple が行います。

### カメラ

カメラは部屋の QR コードを読むときだけ使います。記録も送信もしません。

### 写真

結果の札を共有して「画像を保存」を選ぶと、iOS が写真に追加してよいかを聞きます。Nyani ができるのは、選んだ画像を写真に足すことだけです。写真を読むことはありません。

### 結果の札を送る

結果の札は、どの局のあとでも共有できます（部屋の局も含みます）。画像は iPhone の中で作り、2 匹の猫・勝った人の名前・スコアと、あれば相手との通算（相手の名前つき。部屋では名前の決まりを通った名前）が入ります。共有シートで選んだアプリにだけ渡ります。

### Nyani Plus、ストアの品、応援のおやつ（App 内課金）

購入の処理は Apple が行います。Nyani が支払いの情報を見ることはありません。Apple から受け取るのは、Nyani Plus を持っているか、どのストアの品を持っているか、どの応援のおやつを差し入れたかだけです。

### アプリの中の第三者

任意の対局数集計、ホームの「人気」、オンラインのランキングには、私たちが動かしているサーバーを使います。第三者の分析 SDK や、広告・クラッシュ報告・トラッキングのためのコードは入っていません。

### お問い合わせいただいたとき

フォームは Google フォームです。名前もメールアドレスも聞きません。Nyani の設定から開くと、どのアプリのどの版についてのご連絡かが分かるよう、アプリの名前と版・iOS の版が入った状態で開きます。送る前に確かめて、書き換えられます。書いていただいた内容は Google フォームに保存されます。不具合の修正とアプリの改善にだけ使い、要らなくなったら消します。送った内容を消してほしいときは、もう一度フォームから、どの内容かを書いて送ってください。[Google のプライバシーポリシー](https://policies.google.com/privacy?hl=ja) もご覧ください。

部屋で相手を通報すると、調べられるよう、部屋の番号・相手の名前（名前が出ていなければ二つ名）と猫・日時が入った状態でフォームが開きます。あなたの名前は入りません。送る前に確かめて、書き換えられます。通報は悪用への対応にだけ使い、要らなくなったら消します。

ランキングの名前を通報すると、ゲーム・順位・名前と二つ名・得点・日時が入った状態でフォームが開きます。送る前に確かめて、書き換えられます。使いみちと消す時期は、部屋で通報したときと同じです。

### Apple から届くもの

Apple は開発者に、ダウンロード数などの集計と、iPhone の設定で開発者との共有を選んだ人のクラッシュの記録を渡します。私たちがそこからあなたを特定することはできません。

### 選べること

部屋を使わずに遊ぶこともできます。対局数の集計への協力は、どの遊び方でも任意です。1.4.1 では「設定 → プライバシーポリシー → 集計への協力を停止」からいつでも停止できます。1.4.0 では設定の「遊ばれ方の集計に協力する」を使います。部屋で名前を出したくないときは、部屋に入る前にプロフィールで名前を変えてください。ランキングに名前と最高点を出したくないときは「オフライン」で遊んでください。載せた記録は「設定」の「ランキングの記録を削除」で消せます。アプリを削除すると、キーチェーンにある招待の鍵、にゃんこチケットの記録、iOS 15 での初回インストールの日時のほかは、iPhone に置いたものがすべて消えます。ランキングに出した名前と得点は消えません。

### 年齢区分を上げたゲームでの年齢の確認

一部の地域（米国の一部の州など）の法律は、アプリに、利用者がどの年齢層かを確かめることと、未成年がアプリの重要な変更を使う前に保護者の同意を得ることを求めています。Nyani は Apple の Declared Age Range の仕組みを使って、この決まりがあなたに当てはまるかを Apple に尋ねます。尋ねるのは、アプリを開いたときと、App Store での Nyani の年齢区分を上げたゲームを始めるときです。当てはまる場合は、そのゲームを始めるときに、年齢の範囲を Apple に尋ねます。画面は Apple のもので、共有するかどうかはあなたが選びます。

Nyani が尋ねる境目は 18 歳の 1 つだけです。お住まいの地域によっては、Apple がもっと細かい範囲で答えることがあります。Nyani は答えを iPhone の中で「18 歳未満」か「18 歳以上」かに直し、そのゲームにおうちの人の OK が要るかを決めるためにだけ使います。年齢の範囲は保存せず、私たちの中継サーバーにもほかの誰にも送らず、ほかの目的にも使いません。

上記の旧テスト版のカードゲームでは年齢の条件を個別に確認していました。保護者の同意が必要な未成年の方は遊べず、同意を依頼したり、他のゲームで得た同意を使ったりすることもできませんでした。

おうちの人の OK が要るゲームでは、Apple の PermissionKit を使って、ファミリー共有の保護者に頼めます。頼みと保護者の答えを届けるのは Apple です。新しい iOS では、保護者がスクリーンタイムのパスコードを入れて、その場で認めることもできます。あなたが大人で、決まりがそれを求めるときは、Apple が変更の知らせの画面を 1 度出します。

この場合に Nyani が iPhone の中に残すのは、いまの状態を表す小さな記録（おうちの人の OK が要る、頼んだ、おうちの人が認めた、大人が変更の知らせを確かめた）だけです。アプリを削除すると消えます。年齢制限のないゲームではこうした確認をしません。

### お子さまについて

Nyani は、お子さまを含め誰にも、本名・メールアドレス・電話番号・位置情報を求めません。入力する名前はニックネームで、iPhone の中に置きます。部屋では名前の決まりに通したうえで相手に見せ、中継はそれを保存しません。ランキングのあるゲームで「オンライン」を選ぶと、ニックネームは二つ名と最高点と一緒にほかの人に見えるようになり、ランキングのサーバーに残ります。中継には上に書いた短い期間の部屋の記録が残り、招待の記録には招待の鍵のハッシュを使います。対局数の集計への協力を選んだ場合は、局ごとの乱数も一時保存します。この乱数からお子さまや端末を識別することはできません。

### このポリシーの変更

変えるときは、このページと冒頭の日付を更新します。

### 連絡先

フォーム https://forms.gle/GqJSQ4cF1YpSt5vx5 （アプリは Nyani を選んでください）
