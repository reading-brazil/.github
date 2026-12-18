<p align="center">
  <img src="assets/icon.png" alt="Reading Brazil" width="150">
</p>

<h1 align="center">Reading Brazil</h1>

<p align="center">
  <b>A local cost-versus-accuracy benchmark of open OCR engines on Brazilian documents.</b><br>
  Built at <a href="https://ai-horizon-labs.github.io/">AI Horizon Labs</a>.
</p>

Privacy rules push Brazilian institutions to read their forms and identity documents on their own hardware, and no published benchmark told them which open OCR engine does that well at the lowest cost.

Reading Brazil pairs a Brazilian Portuguese accuracy measurement with a cost measurement on one consumer machine, scoring 14 open engines on forms, identity documents, clean prose and degraded scans.

## What the benchmark found

| | |
|---|---|
| Engines that hold up on all four document types | two, the OCR engine Surya and the vision-language model Qwen2.5-VL |
| Identity fields recovered by Surya | 0.921, more than any vision-language model (the best reaches 0.864) |
| Median time per identity page | from 0.17 s for Tesseract to 19.8 s for dots.ocr |
| Degraded scans under impulse noise | classical pipelines from 0.8 to 70.2, every recent engine at 89.6 or above |
| Rebuilt forms gold, reviewed by two annotators | no error in 250 of 1,428 fields each, accuracy 1.00 [0.985, 1.000] |

The paper appeared at ENIAC 2026, in the undergraduate track.

## The paper page

The project page has the findings as animated figures, the abstract, the links and the citation.

<p align="center">
  <a href="https://reading-brazil.github.io/">
    <img src="assets/page.png" alt="Project page of Reading Brazil" width="720">
  </a>
</p>

## Repositories

<table>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/CristhianKapelinski/ocr-ptbr-benchmark"><img src="assets/icon.png" alt="ocr-ptbr-benchmark" width="120"></a>
</td>
<td valign="middle">
<a href="https://github.com/CristhianKapelinski/ocr-ptbr-benchmark"><b>ocr-ptbr-benchmark</b></a><br>
The benchmark of the paper, with the code and data behind its numbers. It stays at its original address because the published paper cites it.
</td>
</tr>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/reading-brazil/reading-brazil.github.io"><img src="assets/page.png" alt="reading-brazil.github.io" width="280"></a>
</td>
<td valign="middle">
<a href="https://github.com/reading-brazil/reading-brazil.github.io"><b>reading-brazil.github.io</b></a><br>
The source of the project page, in English, Portuguese and Spanish.
</td>
</tr>
</table>

## People

We work at [AI Horizon Labs](https://ai-horizon-labs.github.io/), a research group on
artificial intelligence and software engineering at the Universidade Federal do Pampa
(UNIPAMPA), on the Alegrete campus in Rio Grande do Sul, Brazil.

<table>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/CristhianKapelinski"><img src="https://github.com/CristhianKapelinski.png?size=200" width="120" alt="Cristhian Kapelinski"></a>
</td>
<td valign="top">
<b>CRISTHIAN KAPELINSKI</b> works on security, privacy, and machine learning at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA). He has held research fellowships with the Brazilian National Research and Education Network (RNP), where he led the AnonShield and AnonLFI pseudonymization frameworks, with the Instituto Tecnológico de Aeronáutica (ITA), and with the LARC laboratory of the University of São Paulo (USP). His interests include privacy and memorization in language models, their use in security operations and the attacks against them, and large-scale measurement of software ecosystems.
<br><br>
<a href="https://orcid.org/0009-0005-5750-022X">ORCID</a> ·
<a href="http://lattes.cnpq.br/0100277568164430">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=lV1lq-0AAAAJ">Scholar</a> ·
<a href="https://github.com/CristhianKapelinski">GitHub</a> ·
<a href="https://www.linkedin.com/in/cristhiankapelinski">LinkedIn</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">&nbsp;</td>
<td valign="top">
<b>ALINE LUNKES</b>, AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA).
<br><br>
<a href="https://orcid.org/0000-0002-1846-4853">ORCID</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">&nbsp;</td>
<td valign="top">
<b>DANIEL WELFER</b>, Universidade Federal de Santa Maria (UFSM).
<br><br>
<a href="https://orcid.org/0000-0003-1560-423X">ORCID</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">&nbsp;</td>
<td valign="top">
<b>DIONATAN SCHMIDT</b>, AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA).
<br><br>
<a href="https://orcid.org/0009-0006-1453-6860">ORCID</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/inari18"><img src="https://github.com/inari18.png?size=200" width="120" alt="Beatriz Machado"></a>
</td>
<td valign="top">
<b>BEATRIZ MACHADO</b> works on cybersecurity research at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA), on vulnerability analysis, data anonymization, and the use of language models to automate security work. She was a research fellow with the Brazilian National Research and Education Network (RNP), and wrote MulitaMiner, which turns the heterogeneous reports of security scanners into structured records with the help of language models. That work received second place for best paper at WRSeg 2025.
<br><br>
<a href="https://orcid.org/0009-0002-2750-0323">ORCID</a> ·
<a href="http://lattes.cnpq.br/6591374203213574">Lattes</a> ·
<a href="https://github.com/inari18">GitHub</a> ·
<a href="https://www.linkedin.com/in/beatriz18/">LinkedIn</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/diegokreutz"><img src="https://github.com/diegokreutz.png?size=200" width="120" alt="Diego Kreutz"></a>
</td>
<td valign="top">
<b>DIEGO KREUTZ</b> is a professor and researcher at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA), where he has taught since 2008 and coordinates the group. He received the B.S. degree in computer science and the M.Sc. degrees in production engineering and in informatics from the Universidade Federal de Santa Maria (UFSM), and the Ph.D. degree in computing, and has carried out research at the University of Lisbon, the University of Luxembourg and Monash University. His interests include cybersecurity and adversarial AI, language models, AutoML, distributed systems and networks, and software artifact engineering.
<br><br>
<a href="https://orcid.org/0000-0003-0830-0238">ORCID</a> ·
<a href="http://lattes.cnpq.br/2781747995973774">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=JcL8biEAAAAJ">Scholar</a> ·
<a href="https://github.com/diegokreutz">GitHub</a> ·
<a href="https://www.linkedin.com/in/diegokreutz/">LinkedIn</a>
</td>
</tr>
</table>

Lattes is the Brazilian national registry of researcher CVs, maintained by CNPq, the federal
research council.

## Citing

```bibtex
@inproceedings{kapelinski2026readingbrazil,
  author    = {Cristhian Kapelinski and Aline Lunkes and Daniel Welfer and
               Dionatan Schmidt and Beatriz Machado and Diego Kreutz},
  title     = {Reading Brazil: A Local Cost-versus-Accuracy Benchmark of Open OCR Engines on Brazilian Documents},
  booktitle = {Anais do XXIII Encontro Nacional de Intelig{\^e}ncia Artificial e Computacional (ENIAC 2026)},
  year      = {2026},
  pages     = {3379--3390},
  publisher = {SBC},
  address   = {Porto Alegre, RS, Brasil},
  doi       = {10.5753/eniac.2026.31378},
  url       = {https://sol.sbc.org.br/index.php/eniac/article/view/47059}
}
```
