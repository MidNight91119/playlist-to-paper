# Backend from First Principles

Mira and Dev tap the last seat at the same time. Follow the winning booking through the database, the queue, the live seat map and a release to production.

[Download the 12-page PDF](https://raw.githubusercontent.com/MidNight91119/playlist-to-paper/main/backend/Backend-Crash-Course.pdf) · [Source playlist](https://www.youtube.com/playlist?list=PLui3EUkuMTPgZcV0QhQrOcwMPcBCcd_Q1) · [All crash courses](../README.md)

Based on the lessons by Sriniously. Expand a page below to read it here. The PDF has clickable replay times and review links.

## Draw from memory

[Download the editable Excalidraw board](https://raw.githubusercontent.com/MidNight91119/playlist-to-paper/main/backend/Backend-Recall.excalidraw)

Match HTTP replies, settle two competing writes and shade the time when the seat map is stale. Then reconstruct a lost reply, replay events after a disconnect and decide whether to expand a release.

Try frames 01–06 with the PDF closed. Use the page number in the upper right if you get stuck. Compare your answers with the sketches in frame 07.

<details>
<summary>Preview the first exercise</summary>

![Match the outcomes of three seat booking requests to their HTTP status codes](practice.png)

</details>

## Notebook pages

<details open>
<summary><strong>01 &nbsp; Who gets the last seat?</strong></summary>

![How the server settles two requests for seat A2](pages/01.png)

[Video 01 · 02:22](https://www.youtube.com/watch?v=0Rwb4Xmlcwc&t=142s) · [Video 02 · 01:41](https://www.youtube.com/watch?v=3qFjZbFRSAU&t=101s) · [Video 03 · 07:30](https://www.youtube.com/watch?v=6Ss4dJD9Kzg&t=450s) · [Video 04 · 05:19](https://www.youtube.com/watch?v=6fqZs5Z3k9A&t=319s)

</details>

<details>
<summary><strong>02 &nbsp; Read an HTTP exchange</strong></summary>

![The path, body and status codes of a booking request](pages/02.png)

[Video 05 · 07:29](https://www.youtube.com/watch?v=a3C1DMswClQ&t=449s) · [Video 06 · 04:28](https://www.youtube.com/watch?v=SubuU1iOC2s&t=268s) · [Video 07 · 12:57](https://www.youtube.com/watch?v=vzg90tY3uM0&t=777s) · [Video 11 · 21:53](https://www.youtube.com/watch?v=RG6q57DwV8Y&t=1313s)

</details>

<details>
<summary><strong>03 &nbsp; Can Mira read ticket 81?</strong></summary>

![Authentication, permission checks and a scoped SQL query](pages/03.png)

[Video 08 · 18:26](https://www.youtube.com/watch?v=A95rliroC8Q&t=1106s) · [Video 09 · 26:20](https://www.youtube.com/watch?v=qedj_JjjL-U&t=1580s) · [Video 10 · 18:23](https://www.youtube.com/watch?v=hyc-7w3pee8&t=1103s) · [Video 20 · 1:37:31](https://www.youtube.com/watch?v=xB1C1xZZW4k&t=5851s)

</details>

<details>
<summary><strong>04 &nbsp; One seat, two writers</strong></summary>

![Two writers racing to claim one seat in PostgreSQL](pages/04.png)

[Video 12 · 1:01:37](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=3697s) · [Video 12 · 2:17:11](https://www.youtube.com/watch?v=F7Vwp2Xo5Do&t=8231s) · [Video 23 · 1:15:32](https://www.youtube.com/watch?v=bs9MEYRTA30&t=4532s)

</details>

<details>
<summary><strong>05 &nbsp; Which copy can you trust?</strong></summary>

![An inverted index and a timeline of a stale cache entry](pages/05.png)

[Video 13 · 42:48](https://www.youtube.com/watch?v=estH64OkwxU&t=2568s) · [Video 15 · 08:48](https://www.youtube.com/watch?v=7_sovzAhRSM&t=528s) · [Video 05 · 55:20](https://www.youtube.com/watch?v=a3C1DMswClQ&t=3320s)

</details>

<details>
<summary><strong>06 &nbsp; A reply goes missing</strong></summary>

![An idempotency key, outbox and a queue for receipts](pages/06.png)

[Video 05 · 18:03](https://www.youtube.com/watch?v=a3C1DMswClQ&t=1083s) · [Video 14 · 19:24](https://www.youtube.com/watch?v=r-nQsyguU1Y&t=1164s) · [Video 30 · 27:39](https://www.youtube.com/watch?v=eWM0CVReP04&t=1659s) · [Video 30 · 38:58](https://www.youtube.com/watch?v=eWM0CVReP04&t=2338s)

</details>

<details>
<summary><strong>07 &nbsp; Find the slow request</strong></summary>

![One hundred response times and a breakdown of the slowest requests](pages/07.png)

[Video 21 · 08:00](https://www.youtube.com/watch?v=z7kt_p44rjs&t=480s) · [Video 18 · 05:24](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=324s) · [Video 22 · 09:11](https://www.youtube.com/watch?v=sOhAopEwjH4&t=551s)

</details>

<details>
<summary><strong>08 &nbsp; Keep the seating map live</strong></summary>

![Polling versus streaming, fan-out and recovery after a disconnect](pages/08.png)

[Video 22 · 00:43](https://www.youtube.com/watch?v=sOhAopEwjH4&t=43s) · [Video 23 · 09:44](https://www.youtube.com/watch?v=bs9MEYRTA30&t=584s) · [Video 26 · 11:57](https://www.youtube.com/watch?v=wUQryt697cs&t=717s) · [Video 26 · 42:51](https://www.youtube.com/watch?v=wUQryt697cs&t=2571s)

</details>

<details>
<summary><strong>09 &nbsp; Where do the big files go?</strong></summary>

![Direct uploads, multipart retries and byte ranges](pages/09.png)

[Video 24 · 1:16:42](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=4602s) · [Video 24 · 1:24:42](https://www.youtube.com/watch?v=Ie0TjKI9cDI&t=5082s) · [Video 25 · 08:16](https://www.youtube.com/watch?v=iWrVCxexUWY&t=496s) · [Video 25 · 32:51](https://www.youtube.com/watch?v=iWrVCxexUWY&t=1971s)

</details>

<details>
<summary><strong>10 &nbsp; When a service stalls</strong></summary>

![Dividing a deadline between services and draining requests](pages/10.png)

[Video 16 · 10:40](https://www.youtube.com/watch?v=8NaM_9aKS24&t=640s) · [Video 17 · 31:03](https://www.youtube.com/watch?v=GR9NtirPXyc&t=1863s) · [Video 18 · 28:10](https://www.youtube.com/watch?v=5PEuwgLOQQM&t=1690s) · [Video 19 · 17:53](https://www.youtube.com/watch?v=6rfBgphiCWM&t=1073s)

</details>

<details>
<summary><strong>11 &nbsp; Ship a safer change</strong></summary>

![Testing a booking and comparing a canary with the old release](pages/11.png)

[Video 27 · 14:46](https://www.youtube.com/watch?v=HgVrfHX92y4&t=886s) · [Video 28 · 43:06](https://www.youtube.com/watch?v=2_fcv3-XfN4&t=2586s) · [Video 29 · 40:01](https://www.youtube.com/watch?v=CwKsU84jIWs&t=2401s) · [Video 31 · 1:16:26](https://www.youtube.com/watch?v=_E8X5RIJfQ4&t=4586s)

</details>

<details>
<summary><strong>12 &nbsp; Can you run the box office?</strong></summary>

![Eight recall questions and answers about the booking system](pages/12.png)

[Return to the course index](../README.md)

</details>
