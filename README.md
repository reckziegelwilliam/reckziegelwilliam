# Liam Reckziegel

I’m a product engineer in Los Angeles. I track down bugs in React apps and build interactive tools with TypeScript and Python.

**[When Earth Was a Person](https://reckziegelwilliam.github.io/when-earth-was-a-person/)** is a timeline I built from a century of TIME selections. Step from 1987 to 1989. The same initials appear on either side of a spinning planet. [See how I drew it](https://github.com/reckziegelwilliam/when-earth-was-a-person).

## Two changes other maintainers merged

- [Supabase JS #1908](https://github.com/supabase/supabase-js/pull/1908) · I fixed a bug that overwrote a custom token when an app rejoined a private Realtime channel. The fix shipped in [v2.87.1](https://github.com/supabase/supabase-js/releases/tag/v2.87.1).
- [React Starter Kit #2140](https://github.com/kriasoft/react-starter-kit/pull/2140) · I used a cookie hint to route visitors to the homepage or dashboard. The app still checks the session.

## A bug in my own starter

I forced a save to fail in my [task demo](https://agent-ready-shadcn-starter.vercel.app/items). The new task disappeared without a word. The code called `toast()`, but I’d never mounted the component that displays it. [See the fix](https://github.com/reckziegelwilliam/agent-ready-shadcn-starter/pull/13).

[Talk through a failing workflow](https://www.liamrex.io/contact?type=studio) · [Discuss an engineering role](https://www.liamrex.io/contact?type=hire) · [Portfolio](https://www.liamrex.io/)
