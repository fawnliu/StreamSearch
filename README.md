# StreamSearch: What to Search and When to Answer in Streaming Video

[Fang Liu](https://openreview.net/profile?id=~Fang_Liu11)<sup>1</sup>,
[Huankang Guan](https://openreview.net/profile?id=~Huankang_Guan1)<sup>2</sup>,
[Peiwen Sun](https://openreview.net/profile?id=~Peiwen_Sun1)<sup>3</sup>,
[Ke Xu](https://openreview.net/profile?id=~Ke_Xu5)<sup>4</sup>,
[Yang Bo](https://openreview.net/profile?id=~Yang_Bo7)<sup>2</sup>,
[Dunyuan Xu](https://openreview.net/profile?id=~Dunyuan_Xu3)<sup>3</sup>,
[Xintong Guo](https://openreview.net/profile?id=~Xintong_Guo2)<sup>2</sup>,
[Shuhan LI](https://openreview.net/profile?id=~Shuhan_LI1)<sup>2</sup>,
[Zhenqi He](https://openreview.net/profile?id=~Zhenqi_He2)<sup>5</sup>,
[Yuhao LIU](https://openreview.net/profile?id=~Yuhao_LIU3)<sup>1</sup>,
[Jinpeng Chen](https://openreview.net/profile?id=~Jinpeng_Chen2)<sup>6</sup>,
[Gerhard Petrus Hancke](https://openreview.net/profile?id=~Gerhard_Petrus_Hancke1)<sup>1</sup>,
[Rui Liu](https://openreview.net/profile?id=~Rui_Liu17)<sup>2,†</sup>,
[Rynson WH Lau](https://openreview.net/profile?id=~Rynson_WH_Lau1)<sup>7,†</sup>

<sup>1</sup>&nbsp;City University of Hong Kong &ensp;
<sup>2</sup>&nbsp;Huawei Technologies Ltd. &ensp;
<sup>3</sup>&nbsp;The Chinese University of Hong Kong &ensp;
<sup>4</sup>&nbsp;University of Science and Technology of China &ensp;
<sup>5</sup>&nbsp;The Hong Kong University of Science and Technology &ensp;
<sup>6</sup>&nbsp;ModelBest &ensp;
<sup>7</sup>&nbsp;City University of Hong Kong (Dongguan)

<sup>†</sup> Corresponding authors.

**[arXiv](https://arxiv.org/search/?query=StreamSearch&searchtype=title "Search arXiv for StreamSearch") · [Dataset](https://huggingface.co/datasets/alisn/StreamSearch) · [Project Page](https://fawnliu.github.io/project/streamsearch/index.html)**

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
