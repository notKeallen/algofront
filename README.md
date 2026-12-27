# Algo trading platform, customer portal

The site where customers find trading algorithms for prediction markets, see how they performed and compare the plans.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

<p>
  <img src="images/algo-desktop.jpg" alt="The customer portal: the page of one algorithm with its equity curve, in sample data" width="74%">
  <img src="images/algo-phone.jpg" alt="The same page on a phone" width="21%">
</p>

**Stack:** Next.js · React · TypeScript · Tailwind CSS · Clerk

## What it does

- **Algorithms.** Each one has its own page with an equity curve and statistics.
- **A demo in one click.** On Strike, customers start with the login they already have and never enter a key.
- **Keys stay with the customer.** For Kalshi and Polymarket, the customer runs the executor on their own server. The platform only publishes target positions.

## The rest of the platform

- [Algo trading platform](https://github.com/notKeallen/algoback)
- [Executor](https://github.com/notKeallen/algos-executor)
