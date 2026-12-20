---
title: Code
layout: page
---

<h2>Python packages</h2>

<ul class="entries">
	<li>
		<span class="entry-title">cwgboost</span>
		<span class="entry-meta">Component-wise gradient boosting for additive models, with P-spline and tree-stump base learners. Each feature's estimated effect can be plotted directly, and features that never improve the fit are left out.</span>
		<span class="entry-install"><code>pip install cwgboost</code></span>
		<span class="entry-links">
			<a href="https://pypi.org/project/cwgboost/">PyPI</a>
			<a href="https://github.com/dballinari/ComponentWiseGradientBoosting">GitHub</a>
		</span>
	</li>
	<li>
		<span class="entry-title">volterra-krr</span>
		<span class="entry-meta">Kernel ridge regression with the Volterra reservoir kernel, a next-generation reservoir computing model with infinitely many features and only three hyperparameters.</span>
		<span class="entry-install"><code>pip install volterra-krr</code></span>
		<span class="entry-links">
			<a href="https://pypi.org/project/volterra-krr/">PyPI</a>
			<a href="https://github.com/dballinari/volterra-krr">GitHub</a>
		</span>
	</li>
	<li>
		<span class="entry-title">gtrends-scraper</span>
		<span class="entry-meta">Daily Google Trends data over long time periods. Google Trends only shows daily values for a few months at a time, so the package downloads the range in short pieces, puts them on a common scale and returns one daily series as a pandas DataFrame.</span>
		<span class="entry-install"><code>pip install gtrends-scraper</code></span>
		<span class="entry-links">
			<a href="https://pypi.org/project/gtrends-scraper/">PyPI</a>
			<a href="https://github.com/dballinari/GoogleTrends-Scraper">GitHub</a>
		</span>
	</li>
	<li>
		<span class="entry-title">calibrated-dml</span>
		<span class="entry-meta">Calibrated doubly robust (DML/AIPW) estimators of the average treatment effect when very few or very many units are treated. The propensity score model is trained on an under-sampled, balanced sample and then calibrated back to the original treatment share, which keeps the inverse probability weights stable. Works with any scikit-learn regressor and classifier.</span>
		<span class="entry-install"><code>pip install calibrated-dml</code></span>
		<span class="entry-links">
			<a href="https://pypi.org/project/calibrated-dml/">PyPI</a>
			<a href="https://github.com/dballinari/Calibrating-doubly-robust-estimators-with-unbalanced-treatment-assignment">GitHub</a>
			<a href="https://doi.org/10.1016/j.econlet.2024.111838">Paper</a>
		</span>
	</li>
	<li>
		<span class="entry-title">ps-calibrated-dml</span>
		<span class="entry-meta">Double/debiased machine learning for the average treatment effect with calibrated propensity scores. Within each cross-fitting fold, the out-of-fold propensity scores are calibrated before they enter the inverse probability weights, using Platt scaling, beta calibration, isotonic regression, temperature scaling, Venn-ABERS or a custom method. Works with any scikit-learn regressor and classifier.</span>
		<span class="entry-install"><code>pip install ps-calibrated-dml</code></span>
		<span class="entry-links">
			<a href="https://pypi.org/project/ps-calibrated-dml/">PyPI</a>
			<a href="https://github.com/dballinari/Improving-the-Finite-Sample-Performance-of-DML-with-Propensity-Score-Calibration">GitHub</a>
			<a href="https://doi.org/10.1002/jae.70057">Paper</a>
		</span>
	</li>
</ul>
