




<!-- Improved compatibility of back to top link: See: https://github.com/flAva-ai/flava/pull/73 -->
<a id="readme-top"></a>
<!--
*** Thanks for checking out the Best-README-Template. If you have a suggestion


*** that would make this better, please fork the repo and create a pull request
*** or simply open an issue with the tag "enhancement".
*** Don't forget to give the project a star!
*** Thanks again! Now go create something AMAZING! :D
-->



<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->
<div align="center"> 

![GitHub contributors](https://img.shields.io/github/contributors/flava-ai/flowcode)
![GitHub forks](https://img.shields.io/github/forks/flava-ai/flowcode)
[![GitHub Repo stars](https://img.shields.io/github/stars/flava-ai/flowcode)](https://github.com/flava-ai/flowcode)
[![GitHub Issues](https://img.shields.io/github/issues/flava-ai/flowcode)](https://dude.com)
<!--
![GitHub License](https://img.shields.io/github/license/flAva-ai/flava)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Ffl-ava.vercel.app&link=https%3A%2F%2Ffl-ava.vercel.app)(http://https://flave.vercela.pp)]
-->
<a href="https://github.com/flAva-ai/flava/blob/main/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/flava-ai/flava" /></a> <a href="https://fl-ava.vercel.app"><img src="https://img.shields.io/website?url=https%3A%2F%2Ffl-ava.vercel.app" alt="Website" /></a>

</div>
<div align="center"> 
    
![AwsDiagram](https://flava-ai.github.io/logo3.svg)
</div>




<!-- PROJECT LOGO -->

<div align="center">
<!--  <a href="https://github.com/flAva-ai/flava">
    <img src="images/logo.png" alt="Logo" width="80" height="80">
  </a>
<h3 align="center">FlAva</h3>
-->
  <p align="center">
 Welcome To Our FlAva 
    <br />
    <a href="https://github.com/flAva-ai/flAva-ai.github.io/wiki"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://flowc0de.vercel.app">View Demo</a>
    &middot;
    <a href="https://github.com/flAva-ai/flava/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/flAva-ai/flava/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

https://github.com/user-attachments/assets/b78c116d-fedd-4aee-a834-fb568807fcf0


# Avalanche AI Flow Builder

A visual, node-based editor for Avalanche smart contracts, split into two
deliberately separate surfaces:

- **The canvas** is a deterministic visual programming tool. `Contract`,
  `Variable`, `Struct`, `Mapping`, `Function`, `Modifier`, and `Event` nodes
  compile straight to Solidity via a pure, non-AI compiler
  (`src/lib/compiler.ts`). Nothing on the canvas calls an LLM.
- **The AI Assistant** is a persistent chat panel next to the canvas. It's a
  copilot, not a node — you describe what you want, it proposes a batch of
  node/edge operations, and those get dropped onto the canvas for you to
  keep editing by hand.

## Stack

- **Next.js 15** (App Router, TypeScript)
- **React Flow** for the node canvas
- **Zustand** for canvas state (nodes/edges + the op-application bridge for the assistant) and wallet state
- **viem** for wallet connection (injected provider) and the deploy transaction — no wagmi/RainbowKit
- **solc** (real compiler, server-side) + **@openzeppelin/contracts** for import resolution — actual bytecode, not a stub
- **Claude (Anthropic API)**, used in exactly two places: the Assistant
  panel (via tool-calling) and the Audit action in the Code tab — never
  embedded in a canvas node
- **Tailwind CSS v4** for styling

## How the pieces fit together

```
┌────────────┬─────────────────────────────────────┬──────────────────┐
│  Palette   │  Canvas  |  Code  ← tabs              │  AI Assistant    │
│  (drag     │                                        │  (chat, calls    │
│  nodes in) │  Canvas tab: React Flow graph          │  /api/assistant, │
│            │  (Contract/Variable/Struct/Mapping/    │  proposes ops)   │
│            │  Function/Modifier/Event/Note nodes)   │                  │
│            │  — no AI calls here                    │                  │
│            │                                        │                  │
│            │  Code tab: full syntax-highlighted     │                  │
│            │  compiled Solidity, + Audit /           │                  │
│            │  Deploy-preview sub-tabs                │                  │
└────────────┴─────────────────────────────────────┴──────────────────┘
```

### Canvas → Solidity (deterministic, no AI)

- A `Contract` node is the root. Connect any other node type to it
  (`contract -> node` edge) to make it a member.
- Connect a `Modifier` node's output into a `Function` node's input
  (`modifier -> function` edge) to apply that modifier to the function.
- `src/lib/compiler.ts` walks the graph and emits real Solidity — imports
  for a few common OpenZeppelin parents (`ERC20`, `Ownable`,
  `AccessControl`, `ReentrancyGuard`, `Pausable`, …), structs, events,
  state variables, modifiers, and functions/constructor in order.

### AI Assistant → canvas ops (separate surface)

- `src/app/api/assistant/route.ts` sends the chat history plus a summary
  of the current graph to Claude with a `propose_canvas_changes` tool.
- Claude replies with normal chat text, and — only when asked to build or
  change something — a batch of ops: `add_node`, `add_edge`,
  `update_node`, `remove_node`.
- `useFlowStore.applyAssistantOps` (in `src/lib/flow-store.ts`) resolves
  temporary ids to real node ids, auto-lays-out new nodes near their
  parent, and applies the batch to the canvas.
- The assistant never emits raw Solidity as its answer — it always speaks
  in nodes, so anything it "writes" is inspectable and editable on the
  canvas afterward.

### Wallet connection + real deploy to Fuji

- **Connect Wallet** (top bar) connects an injected browser wallet
  (MetaMask, Core, etc. — anything exposing `window.ethereum`) via a thin
  `viem`-based store (`src/lib/wallet-store.ts`), no wagmi/RainbowKit
  needed. Shows a network badge and offers to switch/add Avalanche Fuji
  if you're on the wrong chain.
- The **Deploy** sub-tab (in the Code tab) is a real three-step flow:
  1. **Compile** — `/api/compile` runs the actual `solc` compiler
     (Node.js, server-side) against the graph's compiled Solidity,
     resolving `@openzeppelin/*` imports straight from `node_modules`.
     Returns a real ABI and bytecode — this isn't illustrative.
  2. **Constructor arguments** — a form generated from the compiled ABI's
     constructor inputs (plus a value field if it's payable).
  3. **Deploy** — signs and sends the deployment transaction from your
     connected wallet via `walletClient.deployContract`, waits for the
     receipt, and links the tx and the new contract address on Snowtrace
     (Fuji).
- Real deploy is **Fuji-only** by design — there's no mainnet deploy
  button, only the mainnet option in the Hardhat script preview (still
  available via "Show Hardhat deploy script instead" further down the
  same tab) for anyone who wants to deploy via their own tooling.

### Other Code-tab utility actions

- **Run audit** — sends the compiled Solidity to Claude for a scored
  security + gas review (`/api/audit`).

### Save to ZIP

**Save to ZIP** (Code tab → Compiled code, next to Copy) downloads a
complete, ready-to-run Hardhat project — not just the `.sol` file:
`contracts/{Name}.sol`, `scripts/deploy.ts`, `hardhat.config.ts` (Fuji +
mainnet networks pre-wired, Solidity version auto-matched to your
contract's pragma), `package.json`, `.env.example`, `.gitignore`, and a
`README.md`. If the constructor takes arguments, the README calls that
out explicitly so it's not a silent deploy failure. Built client-side
with `jszip` — no server round-trip.

## Getting started

```bash
npm install
cp .env.local.example .env.local
# then edit .env.local and set ANTHROPIC_API_KEY
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Pick a **Template**
(top-right dropdown, or the empty-canvas grid) for a ready-made contract,
or drag nodes in from the left panel and connect them yourself. Try asking
the Assistant something like *"add a withdraw function with a reentrancy
guard modifier"*.

## Starter templates

`src/lib/templates.ts` ships six ready-made graphs, each a fully wired
node set you can load, inspect, and keep editing:

| Template | Pattern |
|---|---|
| **Staking Token** | ERC20 + 30-day lock-to-stake, custom `unlocked` modifier |
| **ERC20 Token** | Mintable/burnable token, owner-gated `mint` via `onlyOwner` |
| **NFT Collection** | ERC721 with sequential owner-only minting |
| **Simple Voting** | Struct-backed proposals, one vote per address |
| **Escrow** | Buyer/seller/arbiter release-or-refund pattern |
| **ETH Vesting Wallet** | Linear vesting with `vestedAmount`/`releasable`/`release` |

All six compile cleanly (verified against the compiler directly, not just
visually) and demonstrate the two fields that make inheritance actually
work: a contract's `baseConstructorCalls` (for parent constructors like
`ERC20("Name","SYM")`) and a function's `extraModifiers` (for inherited
modifiers like `onlyOwner` that don't need their own Modifier node).

## API routes

- `POST /api/assistant` — `{ messages, graph }` → `{ reply, ops }`. The
  only route that can add/change canvas nodes, and only because the user
  asked in chat.
- `POST /api/audit` — `{ code }` → `{ score, summary, findings, gasFindings }`
- `POST /api/compile` — `{ code, contractName }` → `{ abi, bytecode, warnings }`, real `solc` compilation
- `POST /api/deploy-preview` — `{ code, contractName, network, constructorArgs? }` → `{ deployScript, abiPreview, notes }` (Hardhat script text, no compilation)

## What's stubbed / not wired up yet

- **No wallet-agnostic connect UI.** Wallet connection uses the raw
  injected-provider API (`window.ethereum`) directly — works with
  MetaMask, Core, and most browser wallets, but there's no WalletConnect
  / mobile-wallet support and no multi-wallet picker.
- **No mainnet deploy.** Real signed deployment is Fuji-only by design;
  mainnet is preview-script-only.
- **No persistence.** Flows and chat history live in memory and reset on
  reload; deployed-contract history isn't saved anywhere either.
- **Single contract per canvas.** The compiler takes the first `Contract`
  node it finds; multi-contract graphs (and cross-contract calls) aren't
  supported yet.
- **No struct-typed function params.** The compiler auto-adds `memory`
  for `string`/`bytes`/array parameter types, but doesn't know your
  custom struct names, so a struct-typed parameter needs `memory` added
  by hand in its type field (e.g. `Proposal memory`).
# flava
# flava



### Built With

This section should list any major frameworks/libraries used to bootstrap your project. Leave any add-ons/plugins for the acknowledgements section. Here are a few examples.

* [![Next][Next.js]][Next-url]
* [![React][React.js]][React-url]
* [![Vue][Vue.js]][Vue-url]
* [![Angular][Angular.io]][Angular-url]
* [![Svelte][Svelte.dev]][Svelte-url]
* [![Laravel][Laravel.com]][Laravel-url]
* [![Bootstrap][Bootstrap.com]][Bootstrap-url]
* [![JQuery][JQuery.com]][JQuery-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

This is an example of how you may give instructions on setting up your project locally.
To get a local copy up and running follow these simple example steps.

### Prerequisites

This is an example of how to list things you need to use the software and how to install them.
* npm
  ```sh
  npm install npm@latest -g
  ```

### Installation

_Below is an example of how you can instruct your audience on installing and setting up your app. This template doesn't rely on any external dependencies or services._

1. Get a free API Key at [https://example.com](https://example.com)
2. Clone the repo
   ```sh
   git clone https://github.com/github_username/repo_name.git
   ```
3. Install NPM packages
   ```sh
   npm install
   ```
4. Enter your API in `config.js`
   ```js
   const API_KEY = 'ENTER YOUR API';
   ```
5. Change git remote url to avoid accidental pushes to base project
   ```sh
   git remote set-url origin github_username/repo_name
   git remote -v # confirm the changes
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
## Usage

Use this space to show useful examples of how a project can be used. Additional screenshots, code examples and demos work well in this space. You may also link to more resources.

_For more examples, please refer to the [Documentation](https://example.com)_

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ROADMAP -->
## Roadmap

- [x] Add ORganisiontal Github
- [x] Add back to top links
- [ ] Add Additional Templates w/ Examples
- [ ] Add "components" document to easily copy & paste sections of the readme
- [ ] Multi-language Support
    - [ ] Chinese
    - [ ] Spanish

See the [open issues](https://github.com/flAva-ai/flava/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTING -->
## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Top contributors:

<a href="https://github.com/flAva-ai/flava/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=flAva-ai/flava" alt="contrib.rocks image" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- LICENSE -->
## License

Distributed under the Unlicense License. See `LICENSE.txt` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTACT -->
## Contact

Your Name - [@your_twitter](https://twitter.com/your_username) - email@example.com

Project Link: [https://github.com/your_username/repo_name](https://github.com/your_username/repo_name)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

Use this space to list resources you find helpful and would like to give credit to. I've included a few of my favorites to kick things off!

* [Choose an Open Source License](https://choosealicense.com)
* [GitHub Emoji Cheat Sheet](https://www.webpagefx.com/tools/emoji-cheat-sheet)
* [Malven's Flexbox Cheatsheet](https://flexbox.malven.co/)
* [Malven's Grid Cheatsheet](https://grid.malven.co/)
* [Img Shields](https://shields.io)
* [GitHub Pages](https://pages.github.com)
* [Font Awesome](https://fontawesome.com)
* [React Icons](https://react-icons.github.io/react-icons/search)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/flAva-ai/flava.svg?style=for-the-badge
[contributors-url]: https://github.com/flAva-ai/flava/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/flAva-ai/flava.svg?style=for-the-badge
[forks-url]: https://github.com/flAva-ai/flava/network/members
[stars-shield]: https://img.shields.io/github/stars/flAva-ai/flava.svg?style=for-the-badge
[stars-url]: https://github.com/flAva-ai/flava/stargazers
[issues-shield]: https://img.shields.io/github/issues/flAva-ai/flava.svg?style=for-the-badge
[issues-url]: https://github.com/flAva-ai/flava/issues
[license-shield]: https://img.shields.io/github/license/flAva-ai/flava.svg?style=for-the-badge
[license-url]: https://github.com/flAva-ai/flava/blob/main/LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/othneildrew
[product-screenshot]: images/screenshot.png
[Next.js]: https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white
[Next-url]: https://nextjs.org/
[React.js]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://reactjs.org/
[Vue.js]: https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D
[Vue-url]: https://vuejs.org/
[Angular.io]: https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white
[Angular-url]: https://angular.io/
[Svelte.dev]: https://img.shields.io/badge/Svelte-4A4A55?style=for-the-badge&logo=svelte&logoColor=FF3E00
[Svelte-url]: https://svelte.dev/
[Laravel.com]: https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white
[Laravel-url]: https://laravel.com
[Bootstrap.com]: https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white
[Bootstrap-url]: https://getbootstrap.com
[JQuery.com]: https://img.shields.io/badge/jQuery-0769AD?style=for-the-badge&logo=jquery&logoColor=white
[JQuery-url]: https://jquery.com 
