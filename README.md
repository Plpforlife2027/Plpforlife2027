# Hi, I'm Benny Lizardo 👋

Game Development student at **Pace University** in New York City 🗽. I build games in Unity and C#, and lately I've been going deep on how online multiplayer games actually work, writing a chess AI in C++, predicting subway crowds with machine learning in Python, teaching kids to code with a Minecraft mod in Java, and making everyday routines easier with a web app in TypeScript.

- 🔭 **Looking for:** software engineering and game development internships in New York or remote
- 🎓 **Graduating:** December 2027

## Featured projects

### [Arena Netcode](https://github.com/Plpforlife2027/arena-netcode)
An online multiplayer arena game in C# and Unity, from the networking up to accounts, matchmaking and a stats site.

- **Instant controls on a slow connection:** 6–43 ms from key press to screen instead of 245–279 ms, at 100 ms ping with 5% packet loss
- **Fair shooting:** 96–100% of shots at a moving target hit with lag compensation, 4–9% without
- **Server in charge:** clients only send the keys they hold, over a custom UDP protocol, so they can't cheat their position
- **Full web side:** log-in, matchmaking and Elo ratings in .NET and PostgreSQL, with a React stats site
- **Load-tested with bots:** 175 matches (700 players) at once on one logical processor
- **377 automated C# tests**, run on GitHub at every push, along with the Docker containers

### [Daily Steps](https://github.com/Plpforlife2027/daily-steps)
A web app in React and TypeScript that shows everyday routines one step at a time. **[Try it in your browser](https://plpforlife2027.github.io/daily-steps/)**

- **Made to be easy to use:** big buttons, help on every step and a voice that reads aloud, following W3C's guide for people with cognitive and learning disabilities
- **Private:** no account, and the routines you make or share never go to a server
- **Works without internet**, with a service worker written by hand
- **Tested in a real browser:** 12 tests that use the keyboard, turn the website off and publish a new version, along with 36 quick tests at every push

### [Chess Engine](https://github.com/Plpforlife2027/chess-engine)
A chess AI written from scratch in C++20, with a 3D game in Unity to play against it. **[Download it for Windows](https://github.com/Plpforlife2027/chess-engine/releases/latest)**

- **Rated about 2040** on the CCRL Blitz computer scale, measured over 300 games
- **28 times faster** after optimizing, with the same best moves and scores
- **Rules checked** against published counts, up to 1.49 billion moves

### [Subway Predictor](https://github.com/Plpforlife2027/subway-predictor)
Machine learning in Python that predicts how busy each of New York City's 424 subway stations will be, hour by hour, one week ahead. **[Try it in your browser](https://plpforlife2027.github.io/subway-predictor/)**

- **Real data:** 2.5 billion subway entries from the MTA, downloaded, checked and cleaned
- **Half the error on holidays:** 23.3% instead of 45.8% for the best simple guess, on 101 days the model had never seen
- **Honest results:** 11.7% off over all days against 12.5% for that guess, with the biggest misses explained

### [Robot Coder](https://github.com/Plpforlife2027/robot-coder)
A Minecraft mod in Java for kids who have never coded. They write a short program, and a robot carries it out in the game. **[Download the mod](https://github.com/Plpforlife2027/robot-coder/releases/latest)**

- **Its own small language:** loops, questions and your own commands, read by a parser written from scratch
- **Mistakes are explained:** "I don't know 'trun left'. Did you mean 'turn'?"
- **Three lessons** that check what the robot did, so there are many right answers
- **Tested in the real game:** five tests play Minecraft by themselves, along with 90 quick checks at every push

## Other projects

| Project | What it is | Built with |
|---|---|---|
| [VR Zombie Shooter](https://github.com/Plpforlife2027/CS357-Project2-VR-Zombie-Shooter) | VR shooter where you grab a rifle and stop zombies that hunt you, animated in code. **[Download it for Windows](https://github.com/Plpforlife2027/CS357-Project2-VR-Zombie-Shooter/releases/latest)** | Unity 6, XR Interaction Toolkit, C# |
| [Full Court Countdown](https://github.com/Plpforlife2027/full-court-countdown) | VR basketball with a skeleton defender that jumps at your shots and falls for pump fakes. **[Download it for Windows](https://github.com/Plpforlife2027/full-court-countdown/releases/latest)** | Unity 6, XR Interaction Toolkit, C# |
| [AR Basketball](https://github.com/Plpforlife2027/Basketball-AR-GAME-) | Mobile AR game with a timing-based shot meter and real ballistic shot arcs | Unity, AR Foundation, C# |
| [Portfolio site](https://plpforlife2027.github.io/project3-Plpforlife2027/) | My personal site with animated canvas scenes for each project | React, JavaScript |
| [Games on itch.io](https://bennyliza20.itch.io/) | 2D Unity games you can play in the browser, including Sprout's Forest Escape (enemy AI, save system) and SkyHop Adventure | Unity, C# |

## Skills

- **Languages:** C#, C++, Python, JavaScript, TypeScript, SQL, Java, HTML/CSS
- **Game dev:** Unity (2D, VR, AR), game networking
- **Web and data:** .NET, React, PostgreSQL, pandas, scikit-learn
- **Tools:** Git, GitHub Actions, Docker, CMake, xUnit, Playwright

## Find me

[Portfolio](https://plpforlife2027.github.io/project3-Plpforlife2027/) · [LinkedIn](https://www.linkedin.com/in/benny-lizardo-631316286) · [itch.io](https://bennyliza20.itch.io/)
