[README .md](https://github.com/user-attachments/files/37032651/README.md)
# Vantera Pulse

**Version 2.1.0 · Windows · 6 languages**

**Monitor your Windows PC, adjust settings and measure what changes.**

Vantera Pulse brings an on-screen FPS overlay, real-game FPS tracking, hardware monitoring, benchmarks and Windows maintenance into one desktop app. Check which apps use the most memory, test your CPU or GPU and roll back individual settings if a change doesn't help.

[English](#english) · [Português](#portugues) · [Español](#espanol) · [Français](#francais) · [Deutsch](#deutsch) · [Italiano](#italiano)

<a name="english"></a>

## What's new in 2.1.0

### On-screen FPS overlay

- Display FPS over the game in your chosen corner.
- Full mode also shows 1% low FPS, GPU, CPU and memory.
- Press `Ctrl+Shift+F9` to hide or show the overlay while playing.
- Runs in a separate window without injecting anything into the game.

Enable it in My games and run Vantera Pulse as administrator. Supports windowed and borderless fullscreen modes, but not exclusive fullscreen.

**Fix:** Uptime is no longer clipped on the Home screen in small windows.

### Real-game FPS tracking (introduced in 2.0.0)

- Measure actual FPS while playing, without injecting anything into the game.
- When the game closes, review average FPS, 1% low FPS, PC usage and temperatures.
- Compare sessions with and without optimization settings to see whether FPS changed.
- Session history stays on your PC and can be deleted.

> [!IMPORTANT]
> FPS measurement requires Vantera Pulse to run as administrator. GPU usage monitoring is available on NVIDIA cards.

### My games (introduced in 1.9.0)

- Automatically discover installed games from Steam, Epic, GOG, Riot, Xbox and other stores, or add games manually.
- Configure graphics card, fullscreen, process priority, power plan and fan settings per game.
- Power plans and fan settings return to their previous values when the game closes.
- Undo changes per game or all at once from the Restore screen.

> [!IMPORTANT]
> Priority, power and fan adjustments require Vantera Pulse to remain running, including in the system tray.

### Benchmark (introduced in 1.8.0)

- 2,500 points represent a reference PC: Core i7-12700, dual-channel DDR4-3200, Samsung 970 EVO Plus 1 TB and GeForce RTX 3060. Twice the score represents twice the measured performance on this scale.
- CPU: six workloads weighted as in Geekbench 6; memory: STREAM copy accounting; disk: SEQ1M Q8T1 and RND4K Q1T1; overall score: geometric mean of component scores.
- The benchmark screen explains scoring and no longer scrolls automatically when a test starts.
- Older results use a different scale and are excluded from history. Reference CPU and GPU scores are estimated from published results; do not compare scores directly with other tools.
- The full benchmark requires 3 GB of free disk space.

### System tray and languages

Closing or minimizing the window keeps Vantera Pulse running near the Windows clock. Choose one of six interface languages using the globe in the top bar.

### Installation and updates

For a first installation, look for `VanteraPulse-Instalador.msi` in the repository's Releases section. Existing users can check for updates in the sidebar. Availability depends on publication of the release.

## Features

| Area | What you can do |
| --- | --- |
| FPS overlay | Display live FPS and hardware metrics in a separate on-screen window. |
| Game FPS tracking | Record average FPS, 1% low, PC usage and temperatures; compare sessions locally. |
| My games | Discover installed games and configure reversible per-game settings. |
| Dashboard | Track CPU and RAM usage, disk space and uptime. See which apps use the most memory. |
| Benchmarks | Run a full CPU, memory, disk and GPU test, or test the CPU or GPU separately. Compare single-core and multi-core scores. |
| Live 3D test | Watch FPS, temperature and power draw at 1080p, 1440p or 4K. The scene stops if the GPU reaches 90 °C. |
| Performance | Review individual tweaks for everyday use or gaming, switch power plans and manage startup apps. |
| Hardware and cooling | Inspect components and drive health. Monitor temperatures and adjust fans and pumps on compatible hardware. |
| Storage | Find files larger than 100 MB, review temporary files and caches before deletion, and open app uninstallers. |
| Security and networking | Run quick, full or folder scans with Microsoft Defender. Test network latency and clear the DNS cache. |
| Repair and recovery | Create a restore point, run Windows repair tools and undo tweaks individually or together. |

## Measure the effect of a change

1. Close demanding apps and run a baseline benchmark. Record the score and, for GPU tests, the resolution.
2. Choose an optimization profile, review the proposed changes and apply one adjustment.
3. Repeat the same test under the same conditions. If the difference is small, run it again to check how much scores vary.
4. Keep the adjustment or undo it from the restoration screen.

> [!IMPORTANT]
> Back up personal files before maintenance. Reverting settings cannot recover deleted files.

---

<a name="portugues"></a>

## Português

Monitore, otimize e teste seu PC Windows.

### Novidades da versão 2.1.0 — FPS na tela

Mostra o FPS sobre o jogo no canto escolhido. No modo completo, exibe também 1% low, GPU, CPU e memória. Use `Ctrl+Shift+F9` para esconder ou mostrar. É uma janela separada, sem injeção no jogo.

Ative em Meus jogos e execute como administrador. Funciona em janela e tela cheia sem bordas, mas não em tela cheia exclusiva.

**Correção:** O tempo ligado não fica mais cortado na tela Início em janelas pequenas.

### FPS das suas partidas (desde a versão 2.0.0)

- Mede o FPS real durante o jogo, sem injetar nada nele.
- Ao fechar o jogo, mostra FPS médio, 1% low, uso do PC e temperaturas.
- Compara partidas com e sem ajustes para verificar mudanças no FPS.
- O histórico fica somente no seu PC e pode ser apagado.

A medição exige execução como administrador. O monitoramento do uso da GPU está disponível em placas NVIDIA.

### Meus jogos (desde a versão 1.9.0)

- Detecta jogos instalados da Steam, Epic, GOG, Riot, Xbox e outras lojas; permite adicionar jogos manualmente.
- Ajustes individuais de placa de vídeo, tela inteira, prioridade, energia e ventoinhas.
- Energia e ventoinhas retornam às configurações anteriores ao fechar o jogo.
- Desfaça ajustes por jogo ou todos de uma vez na tela Restauração.

Prioridade, energia e ventoinhas exigem que o Vantera Pulse esteja aberto, mesmo na bandeja.

**Benchmark:** desde a versão 1.8.0, 2.500 pontos representam o PC de referência descrito acima. Resultados antigos não são comparáveis. O teste completo exige 3 GB livres.

**Instalação:** procure `VanteraPulse-Instalador.msi` em Releases. Para atualizar, consulte o menu lateral.

---

<a name="espanol"></a>

## Español

Supervisa, optimiza y evalúa el rendimiento de tu PC Windows.

### Novedades de la versión 2.1.0 — FPS en pantalla

Muestra los FPS sobre el juego en la esquina elegida. El modo completo incluye FPS del 1 % más lento, GPU, CPU y memoria. Usa `Ctrl+Shift+F9` para ocultar o mostrar la ventana independiente, sin inyección en el juego.

Actívalo en Mis juegos y ejecuta como administrador. Funciona en ventana y pantalla completa sin bordes, pero no en pantalla completa exclusiva.

**Corrección:** El tiempo de actividad ya no se corta en Inicio con ventanas pequeñas.

### FPS de tus partidas (desde la versión 2.0.0)

- Mide los FPS reales mientras juegas, sin inyectar nada en el juego.
- Al cerrar el juego, muestra FPS medios, 1% low, uso del PC y temperaturas.
- Compara partidas con y sin ajustes para comprobar cambios en los FPS.
- El historial se guarda solo en tu PC y se puede borrar.

La medición requiere ejecutar Vantera Pulse como administrador. La monitorización del uso de la GPU está disponible en tarjetas NVIDIA.

### Mis juegos (desde la versión 1.9.0)

- Detecta juegos instalados de Steam, Epic, GOG, Riot, Xbox y otras tiendas; permite añadirlos manualmente.
- Ajustes individuales de tarjeta gráfica, pantalla completa, prioridad, energía y ventiladores.
- El plan de energía y los ventiladores recuperan sus ajustes anteriores al cerrar el juego.
- Revierte los cambios por juego o todos juntos desde Restauración.

La prioridad, la energía y los ventiladores requieren que Vantera Pulse siga ejecutándose, incluso en la bandeja del sistema.

**Benchmark:** desde la versión 1.8.0, 2500 puntos representan el PC de referencia descrito arriba. Los resultados anteriores no son comparables. La prueba completa requiere 3 GB libres.

**Instalación:** busca `VanteraPulse-Instalador.msi` en Releases. Consulta el menú lateral para actualizar.

---

<a name="francais"></a>

## Français

Surveillez, optimisez et mesurez les performances de votre PC Windows.

### Nouveautés de la version 2.1.0 — FPS à l’écran

Affiche les FPS dans le coin choisi. Le mode complet affiche aussi les FPS 1 % low, le GPU, le CPU et la mémoire. Utilisez `Ctrl+Shift+F9` pour masquer ou afficher cette fenêtre séparée, sans injection dans le jeu.

Activez-la dans Mes jeux et lancez Vantera Pulse en tant qu’administrateur. Compatible avec les modes fenêtré et plein écran sans bordure, mais pas avec le plein écran exclusif.

**Correction :** Le temps de fonctionnement n’est plus tronqué sur l’accueil dans les petites fenêtres.

### FPS de vos parties (depuis la version 2.0.0)

- Mesure les FPS réels pendant le jeu, sans rien injecter dans celui-ci.
- À la fermeture du jeu, affiche les FPS moyens, le 1% low, l’utilisation du PC et les températures.
- Compare les parties avec et sans réglages pour observer les variations de FPS.
- L’historique reste sur votre PC et peut être supprimé.

La mesure nécessite une exécution en tant qu’administrateur. Le suivi de l’utilisation du GPU est disponible sur les cartes NVIDIA.

### Mes jeux (depuis la version 1.9.0)

- Détecte les jeux installés depuis Steam, Epic, GOG, Riot, Xbox et d’autres boutiques ; ajout manuel possible.
- Réglages par jeu : carte graphique, plein écran, priorité, alimentation et ventilateurs.
- Le plan d’alimentation et les ventilateurs retrouvent leurs réglages précédents à la fermeture du jeu.
- Annulez les réglages par jeu ou tous ensemble depuis la restauration.

Les réglages de priorité, d’alimentation et de ventilation nécessitent que Vantera Pulse reste actif, même dans la zone de notification.

**Benchmark :** depuis la version 1.8.0, 2 500 points représentent le PC de référence décrit ci-dessus. Les anciens résultats ne sont pas comparables. Le test complet nécessite 3 Go libres.

**Installation :** recherchez `VanteraPulse-Instalador.msi` dans Releases. Consultez le menu latéral pour les mises à jour.

---

<a name="deutsch"></a>

## Deutsch

Überwache, optimiere und teste deinen Windows-PC.

### Neu in Version 2.1.0 — FPS-Overlay

Zeigt FPS in der gewählten Ecke an. Der vollständige Modus zeigt auch 1% Low, GPU, CPU und Arbeitsspeicher. Mit `Ctrl+Shift+F9` lässt sich das separate Fenster ein- und ausblenden, ohne Code ins Spiel einzuschleusen.

Aktiviere es unter Meine Spiele und starte Vantera Pulse als Administrator. Unterstützt Fenster- und randlosen Vollbildmodus, aber keinen exklusiven Vollbildmodus.

**Korrektur:** Die Betriebszeit wird auf der Startseite bei kleinen Fenstern nicht mehr abgeschnitten.

### FPS deiner Spielsitzungen (seit Version 2.0.0)

- Misst die tatsächlichen FPS beim Spielen, ohne etwas in das Spiel zu injizieren.
- Zeigt nach Spielende durchschnittliche FPS, 1% Low, PC-Auslastung und Temperaturen an.
- Vergleicht Spielsitzungen mit und ohne Optimierungen, um FPS-Änderungen zu erkennen.
- Der Verlauf bleibt lokal auf deinem PC und kann gelöscht werden.

Die Messung erfordert Administratorrechte. Die GPU-Auslastung kann bei NVIDIA-Grafikkarten überwacht werden.

### Meine Spiele (seit Version 1.9.0)

- Erkennt installierte Spiele von Steam, Epic, GOG, Riot, Xbox und anderen Stores; manuelles Hinzufügen ist möglich.
- Individuelle Einstellungen für Grafikkarte, Vollbild, Priorität, Energie und Lüfter.
- Energieplan und Lüfter kehren nach dem Spielende zu ihren vorherigen Einstellungen zurück.
- Änderungen pro Spiel oder gemeinsam über die Wiederherstellung rückgängig machen.

Für Prioritäts-, Energie- und Lüfteranpassungen muss Vantera Pulse weiterlaufen, auch im Infobereich.

**Benchmark:** Seit Version 1.8.0 entsprechen 2.500 Punkte dem oben beschriebenen Referenz-PC. Ältere Ergebnisse sind nicht vergleichbar. Der vollständige Test benötigt 3 GB freien Speicherplatz.

**Installation:** Suche `VanteraPulse-Instalador.msi` unter Releases. Updates findest du im Seitenmenü.

---

<a name="italiano"></a>

## Italiano

Monitora, ottimizza e misura le prestazioni del tuo PC Windows.

### Novità della versione 2.1.0 — FPS sullo schermo

Mostra gli FPS nell’angolo scelto. La modalità completa mostra anche 1% low, GPU, CPU e memoria. Usa `Ctrl+Shift+F9` per nascondere o mostrare la finestra separata, senza iniezione nel gioco.

Attivala in I miei giochi ed esegui Vantera Pulse come amministratore. Funziona in finestra e a schermo intero senza bordi, ma non a schermo intero esclusivo.

**Correzione:** Il tempo di attività non viene più tagliato nella schermata Home con finestre piccole.

### FPS delle tue partite (dalla versione 2.0.0)

- Misura gli FPS reali durante il gioco, senza iniettare nulla nel gioco.
- Alla chiusura mostra FPS medi, 1% low, utilizzo del PC e temperature.
- Confronta partite con e senza ottimizzazioni per verificare le variazioni degli FPS.
- La cronologia rimane sul tuo PC e può essere eliminata.

La misurazione richiede l’esecuzione come amministratore. Il monitoraggio dell’utilizzo della GPU è disponibile sulle schede NVIDIA.

### I miei giochi (dalla versione 1.9.0)

- Rileva i giochi installati da Steam, Epic, GOG, Riot, Xbox e altri negozi; consente anche l’aggiunta manuale.
- Impostazioni per gioco: scheda grafica, schermo intero, priorità, alimentazione e ventole.
- Il piano di alimentazione e le ventole tornano alle impostazioni precedenti alla chiusura del gioco.
- Annulla le modifiche per singolo gioco o tutte insieme dalla schermata di ripristino.

Priorità, alimentazione e ventole richiedono che Vantera Pulse rimanga in esecuzione, anche nell’area di notifica.

**Benchmark:** dalla versione 1.8.0, 2.500 punti rappresentano il PC di riferimento descritto sopra. I risultati precedenti non sono confrontabili. Il test completo richiede 3 GB liberi.

**Installazione:** cerca `VanteraPulse-Instalador.msi` in Releases. Controlla gli aggiornamenti nel menu laterale.
