---
title: Research
layout: page
---

<h2>Publications</h2>

<ul class="entries">
{% for p in site.data.publications.published %}{% include publication.html p=p %}{% endfor %}
</ul>

<h2>Working papers</h2>

<ul class="entries">
{% for p in site.data.publications.working %}{% include publication.html p=p %}{% endfor %}
</ul>

<h2>Projects &amp; Funding</h2>

<ul class="entries">
	<li>
		<span class="entry-title">Sustainable Finance and Investor Sentiment</span>
		<span class="entry-meta">WWZ Förderverein project, 2021</span>
	</li>
	<li>
		<span class="entry-title">Sentiment Analysis and Bayesian Model Averaging for Volatility Prediction</span>
		<span class="entry-meta">Swiss National Science Foundation project, 2017–2020</span>
	</li>
	<li>
		<span class="entry-title"><a href="http://sentivol.ch/">SentiVol</a></span>
		<span class="entry-meta">A webpage for daily volatility forecasts based on investor attention, with Francesco Audrino and Fabio Sigrist</span>
	</li>
</ul>
