<picture><source media="(prefers-color-scheme: dark)" srcset="banner.svg"><img src="banner-light.svg" alt="Voix d'IA en temps réel" width="100%"></picture>

[English](README.md) · [Français](README.fr.md)

# Parler à une IA en temps réel : comment ça marche

Le 18 décembre 2026 au soir, un appel vocal avec Claude. Pendant la conversation, Claude cherche sur le web, ouvre des pages, écrit des fichiers. Quand on lui parle de « Skydive », la voix répond qu'elle ne connaît pas. Quatre jours plus tôt, OpenAI avait pourtant sorti un produit de ce nom. Ce guide part de cette soirée pour expliquer, sans jargon, comment fonctionnent les voix d'IA de ChatGPT, Gemini et Claude, ce qu'elles coûtent, et comment en monter une chez soi.

<img src="monde.jpg" alt="image-monde" width="100%">

Tout ce qui suit a été vérifié le 18 décembre 2026. Dans ce domaine, une semaine suffit à tout changer : chaque chiffre porte sa source en bas de page.

## 1. Deux façons de faire parler une machine

<picture><source media="(prefers-color-scheme: dark)" srcset="schemas/deux-architectures-sombre.svg"><img src="schemas/deux-architectures.svg" alt="La chaîne de quatre étapes en haut, le modèle unique en bas, et dans les deux cas un second cerveau qui travaille derrière" width="100%"></picture>

**La chaîne** (les ingénieurs disent « cascade »). Quatre étapes se passent le relais, comme au téléphone avec un standard :

1. un premier programme repère quand vous parlez et quand vous vous taisez ;
2. un deuxième transcrit votre voix en texte ;
3. un troisième, le « cerveau », lit ce texte et écrit une réponse ;
4. un quatrième lit cette réponse à voix haute.

C'est ce qui se passe dans un appel avec Claude : un assistant vocal transcrit ce que vous dites, puis transmet le texte à Claude qui travaille, et relit la réponse. D'où les mots mal entendus, et d'où la capacité de faire un vrai travail pendant qu'on parle.

**Le modèle unique** (« natif », « full duplex »). Un seul programme reçoit le son et rend du son, sans passer par du texte. Il écoute pendant qu'il parle, comme une personne. Vous pouvez dire « mm-hm » sans le couper, l'interrompre au milieu d'une phrase, lui montrer quelque chose à la caméra. C'est le cas de **GPT-Live-1.2** chez OpenAI (sorti le 18 décembre 2026) et de **Gemini Live Duplex 1** chez Google (sorti le 16 décembre 2026).

**Un point souvent ignoré** : ces modèles uniques ont aussi un second cerveau derrière eux. Google l'écrit dans sa documentation : pendant que Duplex vous parle, « un modèle de raisonnement Gemini tourne en arrière-plan » pour chercher sur le web ou lancer des outils, sans laisser de blanc. OpenAI facture à part le modèle d’arrière-plan et les outils de GPT-Live. Un petit modèle rapide tient la conversation, un modèle plus lourd fait le travail. La différence avec la chaîne est donc dans la partie qui vous parle : un seul modèle qui entend et parle d'un côté, quatre étapes en file de l'autre.

## 2. Qui fait quoi, au 18 décembre 2026

| | ChatGPT | Gemini | Claude |
|---|---|---|---|
| Voix | GPT-Live-1.2, modèle unique | Gemini Live Duplex 1, modèle unique | chaîne : transcription, assistant vocal, Claude |
| Caméra et écran en direct | oui | oui, une image par seconde | non dans l'appel |
| « Mm-hm », interruptions naturelles | oui | oui, c'est son point fort | non vérifié |
| Langues | 41 voix, 11 langues | réglé pour l'anglais ; Gemini Live 1 pour plus de 70 langues | voix en 50 langues |
| Faire un vrai travail pendant l'appel | Skydive : pilote le Mac à la voix (14/12, abonnés Pro, hors Union européenne, Royaume-Uni et Suisse) | recherche web et outils en arrière-plan | Claude Code travaille sur les fichiers, le web, les outils |
| Dans l'application grand public | oui | Gemini Live 1 oui, Duplex pas encore | oui |

**Skydive**, sorti le 14 décembre 2026 dans l'application ChatGPT pour Mac, laisse ChatGPT voir l'écran et se servir de l'ordinateur pendant qu'on lui parle. OpenAI annonce qu'il va 17 à 26 fois plus vite que son ancien mode « computer use ». Il demande une confirmation avant d'envoyer un message ou d'effacer définitivement un fichier. Une version Windows est en préparation.

**Les copies libres de Skydive.** Skydive est fermé, et son prix (abonnement Pro à 100 $ par mois selon la presse) comme son absence en Europe ont lancé des copies libres en quelques jours. Elles reproduisent le principe (montrer l'écran, parler, agir avant la fin de la phrase), pas le code. **OpenSky** (saadkamal, créé le 14/12, 5 638 étoiles le 18/12) est une application pour Mac, Windows et Linux, signée et notarisée par Apple. Elle marche avec un compte ChatGPT, une clé API, un serveur à soi (Ollama par exemple), ou **entièrement sur l'ordinateur** : un modèle de vision de 1,9 Go téléchargé une fois, et la transcription Whisper incluse, sans compte ni connexion. **Freefall** a été écrit en une trentaine de minutes avec Skydive lui-même et a dépassé 6 300 étoiles. Un compte sur X accuse OpenAI d'avoir repris une idée publiée des mois plus tôt par Mercury Agent sous le nom d'Optimus ; OpenAI n'a pas répondu, et rien ne montre une reprise de code. Selon une mesure publiée, Skydive réagit à un changement d'écran en environ 0,5 seconde, les copies libres en plus d'une seconde.

## 3. Qui est le meilleur ?

Artificial Analysis fait voter des gens à l'aveugle sur des conversations avec des agents vocaux. Classement lu le 18 décembre 2026 au soir :

| Rang | Système | Type | Score |
|---|---|---|---|
| 1 | Gemini Live Duplex 1 | modèle unique | 1106 |
| 2 | Cartesia Managed Agents | chaîne, cerveau GPT-5.5 | 1104 |
| 7 | Gemini 3.8 Live | modèle unique | 1052 |
| 11 | Phonic 1.1 | modèle unique | 1038 |
| 18 | GPT-Live-1.2 (Astra, high) | modèle unique | 995 |

Deux choses à retenir. Une chaîne bien construite arrive à égalité avec le meilleur modèle unique. Et GPT-Live-1.2, sorti le jour même, n'est que 18e pour l'instant. Claude ne figure pas dans ce classement. Aucun test public ne compare la vitesse de réaction des trois produits sur la même épreuve.

## 4. Abonnement ou paiement à la minute ?

Un abonnement (ChatGPT, Gemini, Claude, Grok) donne accès à l'application. Pour brancher une voix sur ses propres outils, on passe en général par une **API**, c'est-à-dire un accès payé à l'usage.

| Voix | Prix par l'API | Remarque |
|---|---|---|
| GPT-Live-1.2 | 0,05 $/min (audio), 0,07 $/min avec vidéo, 0,02 $/min en attente | modèle d'arrière-plan et outils en plus |
| Gemini Live Duplex 1 | **gratuit** sur l'offre gratuite ; 0,09 $/min en payant, 0,105 $ avec vidéo | sur l'offre gratuite, Google peut utiliser les échanges pour améliorer ses produits |
| Gemini Live 1 | gratuit sur l'offre gratuite ; environ 0,02 $/min en payant | plus de 70 langues |
| Grok Voice | 0,05 $/min au lancement, 0,08 $/min selon des sources tierces plus récentes | prix actuel non confirmé sur la page officielle |

**Ce qu'on peut faire avec ses abonnements, sans clé payante :**

- **Le cerveau** tourne sur abonnement : Claude Code avec un abonnement Claude, Codex avec un abonnement ChatGPT.
- **La voix GPT-Live** : des projets libres l'utilisent par `codex app-server`, l'outil officiel de Codex, avec le compte ChatGPT déjà connecté, sans clé API. C'est le cas de GPT-VoiceCoding, qui pilote des sessions Claude Code et Codex, et d'opencode-gpt-live. Ces projets précisent qu'ils ne sont pas liés à OpenAI et qu'OpenAI peut changer ce service à tout moment. À l'inverse, Full-Duplex Code écrit que la connexion par compte ChatGPT ne donne pas accès à la voix et demande une clé API.
- **La voix Gemini** : gratuite par l'offre gratuite de l'API, avec la réserve sur l'usage des données. À éviter pour un sujet confidentiel.

## 5. Le faire dans Claude Code

Anthropic propose aujourd'hui une **dictée** dans Claude Code : on garde la barre d'espace enfoncée, on parle, on relâche. Elle ne coûte rien de plus et ne compte pas dans les limites d'usage. Elle va dans un seul sens : Claude répond par écrit. L'appel vocal à deux sens existe dans l'application de bureau Claude, pas dans le terminal.

Pour avoir une conversation à deux voix avec Claude Code, des développeurs ont construit des passerelles. Toutes suivent le même plan : une voix rapide devant, Claude Code derrière.

| Projet | Voix devant | Ce qu'il faut | Remarque |
|---|---|---|---|
| Jev-Interaction | chaîne, voix au choix (dont locale) | plugin Claude Code | 250 étoiles ; gère les « mm-hm » et les silences ; ces décisions passent par un service en ligne payant (Jev, 0,042 $ par million de jetons) |
| icode-dive | Gemini Live ou Qwen-Omni | se présente comme une alternative libre à Skydive | 561 étoiles, très actif |
| OpenLive | tout en local (détection, transcription, voix) | Claude Code par le protocole ACP | 448 étoiles, licence MIT annoncée |
| GPT-VoiceCoding | GPT-Live sur abonnement ChatGPT | Codex connecté, macOS | 91 étoiles |
| Full-Duplex Code | GPT-Live | clé API OpenAI payante | suit ce que fait l'agent et le résume |
| paul-voice | chaîne locale, français et anglais | Mac Apple Silicon | on peut couper la voix en parlant, sans casque |
| duck_talk | Gemini Live | clé Gemini | ancien (septembre 2026) |

Les étoiles sont relevées le 18 décembre 2026. Deux ont été essayés pour ce guide, sur un Mac à puce M5 Pro.

**paul-voice**, le 18 décembre 2026. Avec une question enregistrée en français, la transcription était exacte, la réponse parlée en français, et le premier mot est arrivé 1,8 seconde après la fin de la question. Il a fallu fixer une bibliothèque (`tokenizers` sous la version 1.0), dont la nouvelle version cassait la voix. En vrai usage, trois défauts sont apparus : il lisait à voix haute les lignes de commande (corrigeable), il bouclait en redemandant l'accord pour une action, et surtout **il travaille dans sa propre fenêtre, avec ses propres agents cachés**, pas dans la session Claude Code qu'on a sous les yeux. Ce dernier point tient à sa conception : il convient pour discuter, pas pour piloter la session qu'on regarde.

**Jev-Interaction**, la nuit du 18 au 19 décembre 2026. Lui s'installe comme extension de la session Claude Code visible : ce qu'on dit arrive dans cette session, et tout reste affiché à l'écran. On peut lui donner une transcription et une voix locales par son option « compatible OpenAI » : ici, la transcription Kyutai `stt-1b-en_fr` (français et anglais) et la voix Kyutai Pocket TTS en français, toutes deux sur le Mac. Résultat du premier essai : le français était bien compris, les réponses rapides, et il glissait des « mm-hm » pendant qu'on parlait. Trois réserves. Son personnage par défaut parle anglais : il faut lui donner un profil en français. Une voix locale ne change pas de langue en cours de phrase, donc une réponse en anglais sort avec la voix française. Et il entend tout ce qui passe dans la pièce : une autre voix artificielle allumée à côté brouille la conversation, il faut un casque et une seule voix à la fois. Le juge qui décide quand parler reste un service en ligne payant : l'essai de quatre minutes l'a appelé 30 fois ; le coût réel n'est pas encore relevé.

Les autres n'ont pas été testés. À noter : un logiciel de dictée comme VoiceInk ne fait que la moitié du chemin. Il transforme la voix en texte, mais ne répond pas à voix haute.

**Un piège à connaître si l'on construit soi-même** : Google demande que les outils appelés pendant une conversation Duplex répondent en moins de 15 à 20 secondes. Une tâche longue de Claude Code doit donc être lancée en arrière-plan : la voix répond « c'est parti », puis donne le résultat quand il arrive.

## 6. Filmer et poser des questions à voix haute

C'est ce que font GPT-Live-1.2 et Gemini Live Duplex 1 : on montre un objet ou son écran à la caméra, on commente, on pose des questions, et le modèle répond en regardant. Gemini regarde une image par seconde. Par l'API, la vidéo coûte 0,02 $ de plus par minute chez OpenAI et 0,015 $ chez Google ; elle est gratuite sur l'offre gratuite de Gemini.

En local, des modèles ouverts savent écouter, regarder et parler :

- **MiniCPM-o 4.5** (OpenBMB, licence Apache 2.0, février 2026), marqué « full duplex » ;
- **Qwen3-Omni 30B-A3B** (Alibaba, septembre 2025) ;
- **LFM3-Omni-2B** (Liquid AI, octobre 2026), très léger, parle français ; licence maison de Liquid AI, à lire avant tout usage commercial.

Pour l'équivalent de Skydive (parler à l'ordinateur pendant qu'il agit à l'écran), voir les copies libres en section 2 : **OpenSky** est la seule trouvée qui tourne entièrement sans connexion. **icode-dive** ajoute la voix à Claude Code mais demande un modèle temps réel en ligne (Qwen-Omni ou Gemini Live) ; **open-skydive** envoie la voix et la vidéo de l'écran à Gemini Live ou à OpenAI Realtime.

Ces modèles ouverts pensent avec leur propre cerveau : ils ne savent pas piloter Claude Code ni vos fichiers sans un montage autour. Aucun n'a été mesuré pour ce guide.

## 7. Chez soi : sur l'ordinateur portable ou sur une autre machine ?

**Une chaîne locale, ça marche.** Construite en août 2026 sur une tour équipée d'une carte graphique RTX 5090 (Pipecat pour l'orchestration, Parakeet pour la transcription, Chatterbox pour la voix, Claude comme cerveau), elle répondait en 2,0 à 2,6 secondes. Le plus lent était le cerveau, appelé sur internet. Les services commerciaux visent moins d'une seconde.

**La distance ne compte presque pas.** Mesure du 18 décembre 2026 au soir, d'un ordinateur portable vers deux tours de la même ville, par Tailscale (un réseau privé entre ses propres machines) : 6 et 7 millisecondes, en liaison directe. C'est trois cents fois moins que le temps de réponse de la chaîne. On peut donc installer les modèles sur une tour puissante et s'en servir depuis son portable comme d'un service gratuit. Tailscale ne ralentit vraiment que lorsqu'il ne trouve pas de chemin direct et passe par un relais : la commande `tailscale ping <machine>` dit lequel des deux il utilise.

**Où mettre quoi.** La transcription et la voix tiennent sur une carte graphique de 24 à 32 Go. Un Mac à puce Apple fait tourner la transcription (MLX). Le cerveau reste le point dur : un modèle local assez intelligent pour remplacer Claude demande beaucoup plus de mémoire, et il ne sait pas faire ce que fait Claude Code.

## 8. Dans le terminal cmux

cmux (Manaflow) est un terminal pour Mac pensé pour les agents de code. Sa version **2.0.0 est sortie le 17 décembre 2026** : nouvelle interface, fenêtres de discussion avec tous les agents, navigateur intégré, application iPhone.

- **La voix** : l'application iPhone de cmux a une dictée. L'offre payante « Founders Edition » annonce depuis juillet un accès anticipé à un « Voice mode ». Des acheteurs demandaient encore fin août et début septembre comment l'activer, et rien n'apparaît sur la voix dans le journal des versions. Une demande de mode vocal pour la version Mac est ouverte sur GitHub depuis le 3 novembre, sans réponse. En attendant, la dictée de Claude Code fonctionne dans cmux, et les passerelles de la section 5 aussi.
- **Windows** : le site de cmux contient déjà le texte d'une page de téléchargement pour Windows (installateur pour Windows 10 et plus), mais l'adresse renvoie « page introuvable » au 18 décembre. Préparé, pas encore sorti.

## 9. Ce qui reste incertain

- L'intérieur de GPT-Live et de Gemini Duplex n'est pas publié en détail : ce guide s'appuie sur ce que disent leurs éditeurs.
- Le nombre exact de modèles dans l'appel vocal de Claude n'est pas documenté par Anthropic.
- Le classement d'Artificial Analysis mesure une préférence humaine, pas la vitesse ni l'exactitude.
- Le passage de GPT-Live par l'abonnement ChatGPT repose sur des projets indépendants et peut cesser.

## Sources

- OpenAI, [fiche GPT-Live-1.2](https://developers.openai.com/api/docs/models/gpt-live-1.2) et [tarifs](https://developers.openai.com/api/docs/pricing)
- [Neowin](https://www.neowin.net/news/openai-ups-chatgpts-voice-model-game-with-gptlive12/), [UG Diplomat](https://ugdiplomat.com/openai-rolls-out-gpt-live-new-ai-model-that-can-see-listen-and-speak-simultaneously/) : GPT-Live-1.2, voix et langues
- [TechCrunch](https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/), [MacRumors](https://www.macrumors.com/2026/12/14/openai-skydive-real-time-mac-control/), [The National](https://www.thenationalnews.com/future/technology/2026/12/15/openai-launches-skydive-as-fastest-way-for-ai-to-operate-a-computer/) : Skydive
- Google, [Gemini Live Duplex 1](https://aistudio.google.com/docs/live-api/duplex), [tarifs](https://aistudio.google.com/docs/pricing), [fiche du modèle](https://deepmind.google/models/model-cards/gemini-live-duplex-1/)
- Artificial Analysis, [Speech Agent Arena](https://artificialanalysis.ai/speech-to-speech/arena)
- xAI, [Grok Voice Agent API](https://x.ai/news/grok-voice-agent-api) ; [eesel](https://www.eesel.ai/blog/grok-voice-3-pricing) pour le tarif plus récent
- Anthropic : [dictée de Claude Code](https://code.claude.com/docs/en/voice-dictation) ; [TechCrunch, voix de Claude, 17/12/2026](https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/)
- Passerelles : [Jev-Interaction](https://github.com/native-bond-lab/Jev-Interaction), [icode-dive](https://github.com/icodehq/icode-dive), [OpenLive](https://github.com/katipally/openlive), [GPT-VoiceCoding](https://github.com/Simon-AI-coding/GPT-VoiceCoding), [opencode-gpt-live](https://github.com/malhashemi/opencode-gpt-live), [Full-Duplex Code](https://github.com/wedgeCountry/full_duplex_code), [paul-voice](https://github.com/jplot/brain-vocal), [duck_talk](https://github.com/dhuynh95/duck_talk), [open-skydive](https://github.com/rikinshah787/open-skydive)
- [OpenSky](https://github.com/saadkamal/opensky) et [son mode local](https://github.com/saadkamal/opensky/blob/main/docs/local.md) ; [36Kr](https://eu.36kr.com/en/p/4114212328785665) et [Shovels & Signals](https://shovelssignals.beehiiv.com/p/openai-charges-100-month-for-skydive-and-won-t-sell-it-in-europe-of-course-github-cloned-it) : copies libres de Skydive ; [GitHub Projects sur X](https://x.com/GithubProjects/status/2132873642174447686) : accusation à propos de Mercury Agent ; [TypeSafe](https://typesafe.ai/pricing) : prix du service Jev
- Modèles ouverts : [MiniCPM-o 4.5](https://huggingface.co/openbmb/MiniCPM-o-4_5), [Qwen3-Omni](https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct), [LFM3-Omni-2B](https://huggingface.co/LiquidAI/LFM3-Omni-2B)
- cmux : [GitHub](https://github.com/manaflow-ai/cmux), [demande de mode vocal](https://github.com/manaflow-ai/cmux/issues/33704), [demande Windows](https://github.com/manaflow-ai/cmux/issues/1012), annonce de la v2.0.0 sur le Discord Manaflow (17/12/2026)

---

État vérifié au 18 décembre 2026.

Ismaël Joffroy Chandoutis, 2026. Textes sous licence [CC BY-SA 4.0](LICENSE).

Par [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
