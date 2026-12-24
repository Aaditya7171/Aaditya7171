<a href="https://voidaditya.in/"><img src="./assets/final-aditya.svg" width="100%" alt="Hi, I’m Aditya Tomar, a backend developer. Visit my portfolio."></a>

<p align="center">
  <strong>Open to full-time backend roles</strong>
</p>

<p align="center">
  <a href="https://voidaditya.in/"><img src="./assets/portfolio-link.svg" width="128" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/aaditya7171/"><img src="./assets/linkedin-link.svg" width="128" alt="LinkedIn"></a>
</p>

I build backends with **Node.js, Express, TypeScript and PostgreSQL**. My favorite bugs tend to start with a question like “What if Stripe sends that payment event twice?”

I’m working on [FootageFlow](https://github.com/Aaditya7171/FootageFlow) and learning AWS with EC2 and RDS. Up next is a playground for my LLM Gateway.

## Inside three of my projects

<p align="center">
  <a href="https://github.com/Aaditya7171/FootageFlow"><img width="32%" src="./assets/footageflow.svg" alt="FootageFlow repository"></a>
  <a href="https://github.com/Aaditya7171/llm-gateway"><img width="32%" src="./assets/gateway.svg" alt="LLM Gateway repository"></a>
  <a href="https://github.com/Aaditya7171/sneakdrop-assignment"><img width="32%" src="./assets/sneakers.svg" alt="SneakerDrop repository"></a>
</p>

<details>
<summary><strong>FootageFlow</strong> · How do you find a line in hours of footage?</summary>

I remember what someone said in a video long after I’ve forgotten where they said it. So I built a way to search the transcript and jump back to the clip.

Whisper gives me a start and end time for each segment. I split that time evenly between words, which works until someone pauses mid-sentence. That’s why I’d start playback at the beginning of the matching segment in the next version.

[See the timestamp calculation](https://github.com/Aaditya7171/FootageFlow/blob/master/backend/services/groqWhisperService.js#L120-L145) · [Try FootageFlow](https://footage-flow-zeta.vercel.app/login) (sign-in required)

</details>

<details>
<summary><strong>LLM Gateway</strong> · Two requests arrive with one call left. Who gets it?</summary>

Both models share a quota. If each request reads the balance before either writes to it, both could see one call left. I put the check and the reservation in the same PostgreSQL update.

```sql
UPDATE gateway_keys
SET used_requests = used_requests + 1
WHERE id = $1 AND active AND used_requests < request_limit
RETURNING id
```

Only the request that gets a row back can reach the model. I count timeouts too, because the provider may already have started work.

[Read the full query](https://github.com/Aaditya7171/llm_gateway/blob/main/budget.js#L1-L17) · [See the quota tests](https://github.com/Aaditya7171/llm_gateway/blob/main/test/budget.test.js)

</details>

<details>
<summary><strong>SneakerDrop</strong> · What happens when the five-minute hold expires?</summary>

I borrowed the idea from booking movie seats. When two buyers want the last pair, the checkout route locks the inventory row, checks stock and creates a hold in one transaction. The second buyer can join the waitlist.

When time runs out, a background job offers the pair to the next eligible buyer. If the queue is empty, it puts the pair back in stock.

[Follow the checkout transaction](https://github.com/Aaditya7171/sneakdrop-assignment/blob/main/backend/src/routes/shop.ts#L13-L73) · [Try SneakerDrop](https://sneakdrop-hq.vercel.app/) (sign-in required)

</details>

## At Integra Magna

**Backend Developer Intern** · March – September 2026

> A customer pays at 9 AM for a 10 AM pickup. When should the barista start making the coffee?

That question shaped my work on [Surge Coffee](https://surgecoffee.ae/). I worked on pickup slots, Stripe payments and a live order board. We used Socket.IO to show staff which orders needed attention now and which were scheduled for later.

I also helped move [White Mantis](http://whitemantis.ae/) from Vercel to Coolify and managed backend deployments on a VPS with Docker.

<details>
<summary><strong>Three tools I built for the team</strong></summary>

- **WorkPDF** - I added magic-link sign-in and permissions based on each person’s role.
- **Meeting Recorder** - I built a browser recorder that emailed minutes and saved recordings to the team’s network storage.
- **Notion Call Notes** - I automated call summaries so the team could find past decisions in Notion.

</details>

## Tools I reach for

<p>
  <img src="./assets/backend.svg" width="295" alt="TypeScript, Node.js, PostgreSQL and Prisma">
  <img src="./assets/tooling.svg" width="370" alt="Docker, React, Git, C++ and AWS">
</p>

I practice algorithms in C++ on [LeetCode](https://leetcode.com/u/aditya1919/), [GeeksforGeeks](https://www.geeksforgeeks.org/profile/risingadasnb) and [HackerRank](https://www.hackerrank.com/profile/risingaditya91).

---

<p>Pet Miso, my code reviewer</p>

<p align="center">
  <img src="./assets/miso.svg" width="136" alt="Miso closes her eyes and leans in for a pet as hearts float up."><br>
  <em>“Approved. Please merge and refill my bowl.”</em><br><br>
  <a href="https://voidaditya.in/">Find Miso on my portfolio →</a>
</p>

