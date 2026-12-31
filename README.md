## Hi, I'm Ahmed

I'm a final-year Computer and Communication Engineering student at Cairo University, graduating in June 2027. I like building software end to end: the backend, the app people use, and the setup that gets it running. My projects so far cover backend services, cloud and automation, mobile AR, and machine learning.

**I'm looking for a software or technology internship**, in Cairo or remote. The best way to reach me is by email: **[ahmedwaelmoh1@gmail.com](mailto:ahmedwaelmoh1@gmail.com)**. I'm also on [LinkedIn](https://www.linkedin.com/in/ahmed-wael-mohamed) and [Kaggle](https://www.kaggle.com/ahmedwaelmoh).

## Main projects

### [SupportTool](https://github.com/AH-WAEL/SupportTool) (team)
A live alert system for support teams. Each alert is a card that runs its own SQL check on a schedule, and the results appear on users' screens as they come in.
- Each card has its own database, interval and threshold, and can be added, changed or removed while the system is running.
- Checks run only when someone assigned to the card is online, and a slow check never overlaps with its next run.
- Four backend services plus a Windows desktop client, run with Docker Compose.
- **My part:** most of the login service (JWT with refresh tokens), plus work on the scheduler, card endpoints, live updates and soft delete.

`ASP.NET Core 8` `SignalR` `SQL Server` `Docker` `WinForms`

### [Order platform](https://github.com/AH-WAEL/OrderDesktopApp)
Separate login, product and live order services behind one Windows desktop app.
- New orders arrive through a RabbitMQ queue and are pushed to every open client over SignalR, with no refreshing.
- Users and admins have different permissions, and the desktop app renews expired logins by itself.
- Azure Pipelines builds and deploys the API to a self-hosted machine.

`ASP.NET Core 8` `EF Core` `RabbitMQ` `Redis` `SignalR` `Azure Pipelines`

### [GoKemet AR prototype](https://github.com/AH-WAEL/AR_test) (graduation project, in progress)
An early prototype for an AR tourism app for Egypt, which I'm working on in a team of four. Point the phone at a printed image or a flat surface and a 3D model appears there and stays in place.
- Runs on both Android and iPhone from one codebase, and follows the image when it moves.
- GitHub Actions builds the iPhone app in the cloud, so no Mac is needed.

`Flutter` `ARCore` `ARKit` `GitHub Actions`

### [LinkedIn clone](https://github.com/team-8-SW) (team)
A full social network built as a software engineering course project, with separate frontend and backend teams.
- **My part:** getting it online and keeping it deployable. I packaged the app in containers, automated the builds, and set it up on separate Azure virtual machines behind HTTPS, with the databases closed to the internet.
- I also worked on login and permissions in the backend.

`Azure` `Docker Compose` `Jenkins` `GitHub Actions` `Nginx` `Node.js`

### [Life in Weeks](https://github.com/AH-WAEL/life-weeks) ([try it](https://ah-wael.github.io/life-weeks/))
A goal and habit tracker that shows your life as a grid of weeks.
- Works offline, keeps your data on your own device, and can sync through your own Google Sheet.
- Has reminders, backup and restore, light and dark themes, and an iPhone home screen widget.

`JavaScript` `HTML/CSS`, no frameworks

### [CI pipeline for a React app](https://github.com/AH-WAEL/cicd-react-app)
Every push is linted, tested and built, then published as a Docker image tagged with the exact commit it came from. The pipeline is mine; the app came from the instructor.

`GitHub Actions` `Docker` `GHCR`

## AI and data projects

- **[Reinforcement learning agents](https://github.com/AH-WAEL/assignment-4-Reinforcement-4-)** (team of two): A2C, PPO, SAC and DDQN written in PyTorch and compared across three environments and 81 tuning runs, with a report on what worked and what didn't.
- **[Formula 1 predictions](https://github.com/Adamelmasry52/CMPS451-Big-Data---Sp26)** (team): I built the prediction notebook in PySpark, from cleaning the race data to models that predict finishing position and who reaches the podium.
- **Arabic student ID scanner** (team): reads names and numbers from photos of ID cards. I worked on cleaning up the images and reading the Arabic text, and compared a vision-language model with our OCR pipeline.
- **[Franco-Arabic to Arabic](https://www.kaggle.com/code/ahmedwaelmoh/11d-holdout-bilstm)** (team): turns Arabic typed in English letters into Arabic script. I ran the final evaluation of one of our models on 27,147 unseen texts.
- **[Machine fault detection from sound](https://github.com/AH-WAEL/machine-fault-detection)** (team of four): a PyTorch neural network that listens to a recording and tells which of three machines it is and whether it's running normally.
- **Stock market chatbot** (CI Capital internship): a FastAPI prototype that answers questions about companies on the Egyptian Exchange, using only the figures it is given.

## University projects

- **Wall-following car** (Arduino, C/C++, team project): a small car that drives itself between walls, using infrared and ultrasonic sensors. I built the hardware and wrote the driving code, including the PD controller that keeps it centred.
- **[CPU scheduler and memory manager](https://github.com/AH-WAEL/os-scheduler-simulator)** (C, team of four): simulates how an operating system shares the processor between programs, with four scheduling algorithms and buddy memory allocation. I wrote the round robin scheduler, the process launching and the performance statistics, and part of the memory allocator.
- **[Restaurant ordering app](https://github.com/AH-WAEL/food-delivery-desktop-app)** (C#, SQL Server, team of four): a desktop app for customers, restaurants, drivers and admins. I built the order tracking, the driver screens and the customer reviews.
- **[Collaborative text editor](https://github.com/AH-WAEL/collaborative-text-editor)** (Java, WebSockets, team of four): several people edit the same document at once and see each other's cursors, with edits merged without conflicts.
- **Flowchart builder** (C++, team of four): a drawing tool for building flowcharts. I worked on saving, loading and switching to simulation mode.

## Experience

- **EFG Holding**, DevOps intern (2026) and backend intern (2025)
- **CI Capital**, AI / IT intern (2026)
- **Beltone Financial**, DevOps / infrastructure intern (2025)

## Tools I've worked with

- **Languages:** C#, Python, C/C++, JavaScript, Dart, SQL
- **Backend and data:** ASP.NET Core, FastAPI, SQL Server, MySQL, Redis, RabbitMQ, PySpark
- **AI:** PyTorch, OpenCV, EasyOCR
- **Cloud and automation:** Docker, Kubernetes, Azure, GitHub Actions, Azure Pipelines, Jenkins, Nginx, Linux
- **Apps:** Flutter, WinForms
