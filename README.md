<picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 1011px)" srcset="assets/signature-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/signature-dark.svg">
  <img src="assets/signature-light.svg" width="100%" alt="Ismail Hanoun, drawn in three turns: cut into strips by its SHA-256 digest and put back together, formed out of a sound wave, and shown on a meter where ISMAIL and HANOUN, read in base 36, equal 1136460477 and 1045826447">
</picture>

# Build once, check, then ship.

I'm Ismail, a DevOps & DevSecOps engineer. I make apps for the web and the desktop, and pipelines that check them before they go live.

For business inquiries, write to samhanoun00@gmail.com or find me on LinkedIn.

<a href="mailto:samhanoun00@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/email-dark.svg"><img src="assets/email-light.svg" height="36" alt="Email me"></picture></a>&nbsp;
<a href="https://www.linkedin.com/in/ismail-hanoun-884706191/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/linkedin-dark.svg"><img src="assets/linkedin-light.svg" height="36" alt="LinkedIn"></picture></a>

## World-e-Meter, from build to production

<p>
<picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 1011px)" srcset="assets/pipeline-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" width="100%" alt="World-e-Meter, private repository. Drawing of its delivery pipeline: one container image is built with Docker, its contents are listed in an SBOM, it is scanned with Trivy, started read-only as a test, pushed to the registry, signed with Cosign and proposed by digest in a pull request. Dev and prod show the same fingerprint.">
</picture>
</p>

**World-e-Meter** converts units and currencies on the web. Its container image is built once and gets a fingerprint, called a digest. The pipeline lists what is inside, stops on serious security holes that have a fix, starts the image read-only, then pushes and signs it. A pull request asks to deploy the image with that fingerprint, and production gets the one that already ran in dev.

The repository is private, so ask me if you want to see how it works.

## Two apps for Windows

<a href="https://github.com/samhanoun/sonolect"><img src="assets/sonolect.svg" width="408" alt="Sonolect, a Windows desktop app. Drawing: hold a key, speak, and the sentence “See you at ten, I&#x27;ll bring the slides.” is pasted where you are typing"></a>
<a href="https://github.com/samhanoun/QuotaBeacon"><img src="assets/quotabeacon.svg" width="408" alt="QuotaBeacon, a Windows desktop app. Drawing with example numbers: 72% of the 5-hour Claude Code limit is used while 45% of its time has passed, so the app says 27% ahead of budget"></a>

**[Sonolect](https://github.com/samhanoun/sonolect)** turns speech into text, on your own computer by default. Hold a shortcut, speak, let go, and the text lands in the app you are using. It is still early: there are [test builds](https://github.com/samhanoun/sonolect/releases), but they are unsigned and older than the code. Built with Tauri, Rust and React.

**[QuotaBeacon](https://github.com/samhanoun/QuotaBeacon)** shows how much of your Claude Code and Codex limits you have used, next to how much of the time has passed. It is a working prototype in C# and WinUI, inspired by SessionWatcher for macOS. There is no installer yet, so you build it from the source.

## Tools

Docker, GitHub Actions, Trivy, Cosign, TypeScript, Next.js, Rust, Tauri, C#
