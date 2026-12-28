<h1 align="center">StreamSearch: What to Search and When to Answer in Streaming Video</h1>

<p align="center">
  <a href="https://openreview.net/profile?id=~Fang_Liu11">Fang&nbsp;Liu</a><sup>1</sup>,
  <a href="https://openreview.net/profile?id=~Huankang_Guan1">Huankang&nbsp;Guan</a><sup>1</sup>,
  <a href="https://openreview.net/profile?id=~Peiwen_Sun1">Peiwen&nbsp;Sun</a><sup>2</sup>,
  <a href="https://openreview.net/profile?id=~Ke_Xu5">Ke&nbsp;Xu</a><sup>3</sup>,
  <a href="https://openreview.net/profile?id=~Yang_Bo7">Yang&nbsp;Bo</a><sup>4</sup><br>
  <a href="https://openreview.net/profile?id=~Dunyuan_Xu3">Dunyuan&nbsp;Xu</a><sup>2</sup>,
  <a href="https://openreview.net/profile?id=~Xintong_Guo2">Xintong&nbsp;Guo</a><sup>4</sup>,
  <a href="https://openreview.net/profile?id=~Shuhan_LI1">Shuhan&nbsp;LI</a><sup>4</sup>,
  <a href="https://openreview.net/profile?id=~Zhenqi_He2">Zhenqi&nbsp;He</a><sup>5</sup>,
  <a href="https://openreview.net/profile?id=~Yuhao_LIU3">Yuhao&nbsp;LIU</a><sup>1</sup><br>
  <a href="https://openreview.net/profile?id=~Jinpeng_Chen2">Jinpeng&nbsp;Chen</a><sup>6</sup>,
  <a href="https://openreview.net/profile?id=~Gerhard_Petrus_Hancke1">Gerhard&nbsp;Petrus&nbsp;Hancke</a><sup>1</sup>,
  <a href="https://openreview.net/profile?id=~Rui_Liu17">Rui&nbsp;Liu</a><sup>4,†</sup>,
  <a href="https://openreview.net/profile?id=~Rynson_WH_Lau1">Rynson&nbsp;WH&nbsp;Lau</a><sup>7,†</sup>
</p>

<p align="center">
  <sup>1</sup> City University of Hong Kong &nbsp; <sup>2</sup> The Chinese University of Hong Kong<br>
  <sup>3</sup> University of Science and Technology of China &nbsp; <sup>4</sup> Huawei Technologies Ltd.<br>
  <sup>5</sup> The Hong Kong University of Science and Technology &nbsp; <sup>6</sup> ModelBest<br>
  <sup>7</sup> City University of Hong Kong (Dongguan)<br>
  <sup>†</sup> Corresponding authors.
</p>

<p align="center">
  <a href="https://huggingface.co/datasets/alisn/StreamSearch"><strong>Dataset on Hugging Face</strong></a>
</p>

StreamSearch evaluates whether a model can use visual and spoken cues in a live video stream to decide **what to search for on the web** and **when to answer**. Models can only inspect the stream up to the current moment. Even a correct answer earns no credit if it arrives outside the response window.

The benchmark contains **821 open-ended questions across 495 videos**. We group questions by the timing of the cue that identifies the search target.

| Regime | When the cue appears | Questions |
| --- | --- | ---: |
| Backward | Before the question | 127 |
| Instant | Around the time of the question | 238 |
| Future | After the question | 456 |

## Data generation pipeline

We use shot-level captions to draft questions that pair a cue in the video with a fact from the web. We check the questions against the footage and independent web sources, then replay tool calls to verify that the evidence can be retrieved again. Checks for shortcuts and answer agreement vary by batch.

[![StreamSearch data generation pipeline showing video preprocessing, shot-level captioning, question generation and verification, and tool-assisted validation.](assets/data_pipeline.webp)](assets/data_pipeline.webp)

## Evaluation code

Coming soon.

## Citation

Coming soon.
