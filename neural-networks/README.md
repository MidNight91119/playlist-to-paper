# Neural networks

Start with a handwritten 9. Work through the numbers that let a network learn, then see how a model uses context to predict a token or noise to generate an image.

[Download the 9-page PDF](https://raw.githubusercontent.com/MidNight91119/playlist-to-paper/main/neural-networks/Neural-Networks-Crash-Course.pdf) · [Source playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) · [All crash courses](../README.md)

Based on the lessons by 3Blue1Brown, including the guest lesson by Welch Labs. Expand a page below to read it here. The PDF has clickable replay times and review links.

## Draw from memory

[Download the editable Excalidraw board](https://raw.githubusercontent.com/MidNight91119/playlist-to-paper/main/neural-networks/Neural-Networks-Recall.excalidraw)

Build a neuron, plot two gradient steps and trace the loss backwards. Then sample a token, work out which words “bank” can attend to and put the stages of a diffusion model in order.

Try frames 01–06 with the PDF closed. Use the page number in the upper right if you get stuck. Compare your answers with the sketches in frame 07.

<details>
<summary>Preview the first exercise</summary>

![Move the numbers into a neuron diagram to find its weighted sum, pre-activation and output](practice.png)

</details>

## Notebook pages

<details open>
<summary><strong>01 &nbsp; From pixels to a prediction</strong></summary>

![A handwritten nine passes from pixels through a network to a digit score](pages/01.png)

[Video 01 · 03:03](https://www.youtube.com/watch?v=aircAruvnKk&t=183s) · [Video 01 · 09:08](https://www.youtube.com/watch?v=aircAruvnKk&t=548s)

</details>

<details>
<summary><strong>02 &nbsp; Learning by going downhill</strong></summary>

![Loss for a wrong prediction and a step down a cost curve](pages/02.png)

[Video 02 · 03:36](https://www.youtube.com/watch?v=IHZwWFHWa-w&t=216s) · [Video 02 · 06:00](https://www.youtube.com/watch?v=IHZwWFHWa-w&t=360s)

</details>

<details>
<summary><strong>03 &nbsp; Backpropagation, by hand</strong></summary>

![The chain rule applied to two inputs in one sigmoid neuron](pages/03.png)

[Video 03 · 05:14](https://www.youtube.com/watch?v=Ilg3gGewQ5U&t=314s) · [Video 04 · 03:45](https://www.youtube.com/watch?v=tIeHLnjs5U8&t=225s)

</details>

<details>
<summary><strong>04 &nbsp; Predicting the next token</strong></summary>

![Next-token probabilities and how transformer blocks produce scores](pages/04.png)

[Video 05 · 00:33](https://www.youtube.com/watch?v=LPZh9BOjkQs&t=33s) · [Video 06 · 03:03](https://www.youtube.com/watch?v=wjZofJX0v4M&t=183s)

</details>

<details>
<summary><strong>05 &nbsp; Attention reads the context</strong></summary>

![Attention weights for the word bank in two different contexts](pages/05.png)

[Video 07 · 01:39](https://www.youtube.com/watch?v=eMlx5fFNoYc&t=99s) · [Video 07 · 07:41](https://www.youtube.com/watch?v=eMlx5fFNoYc&t=461s)

</details>

<details>
<summary><strong>06 &nbsp; Can two clues recall a fact?</strong></summary>

![A toy feedforward layer combines clues from Ada and Lovelace](pages/06.png)

[Video 08 · 07:44](https://www.youtube.com/watch?v=9-Jl0dxWQs8&t=464s) · [Video 08 · 12:10](https://www.youtube.com/watch?v=9-Jl0dxWQs8&t=730s)

</details>

<details>
<summary><strong>07 &nbsp; Surprise costs bits</strong></summary>

![Bits of surprise, cross-entropy and the cost of a mismatched model](pages/07.png)

[Video 09 · 14:55](https://www.youtube.com/watch?v=GlYgs6v2YfU&t=895s) · [Video 09 · 07:15](https://www.youtube.com/watch?v=GlYgs6v2YfU&t=435s)

</details>

<details>
<summary><strong>08 &nbsp; From noise to a moving scene</strong></summary>

![A boat image demonstrates noise prediction and video generation](pages/08.png)

[Video 10 · 08:42](https://www.youtube.com/watch?v=iv-5mZ_9CPY&t=522s) · [Video 10 · 26:37](https://www.youtube.com/watch?v=iv-5mZ_9CPY&t=1597s)

</details>

<details>
<summary><strong>09 &nbsp; Can you teach it back?</strong></summary>

![Eight questions with answers and the reasoning behind each one](pages/09.png)

[Return to the course index](../README.md)

</details>
