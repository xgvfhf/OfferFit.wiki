<html>
<body>
<!--StartFragment--><h1 data-section-id="jik062" data-start="0" data-end="43">OfferFit — AI-Powered ATS Matching System</h1>
<h2 data-section-id="koz0gr" data-start="45" data-end="75">ML Model Technical Overview</h2>
<p data-start="77" data-end="242">The project implements a transformer-based regression model for predicting ATS (Applicant Tracking System) compatibility scores between resumes and job descriptions.</p>
<p data-start="244" data-end="343">The system uses a BERT architecture fine-tuned for semantic similarity and relevance scoring tasks.</p>
<hr data-start="345" data-end="348">
<h1 data-section-id="1i0080s" data-start="350" data-end="370">Model Architecture</h1>
<h2 data-section-id="exvswv" data-start="372" data-end="385">Base Model</h2>
<pre class="overflow-visible! px-0!" data-start="387" data-end="416"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>bert-base-uncased</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="418" data-end="443">Frameworks and libraries:</p>
<ul data-start="445" data-end="514">
<li data-section-id="jpbilf" data-start="445" data-end="454">
PyTorch
</li>
<li data-section-id="1sbn2d8" data-start="455" data-end="482">
Hugging Face Transformers
</li>
<li data-section-id="l1uupq" data-start="483" data-end="497">
Scikit-learn
</li>
<li data-section-id="16vjbsn" data-start="498" data-end="505">
NumPy
</li>
<li data-section-id="36q50h" data-start="506" data-end="514">
Pandas
</li>
</ul>
<p data-start="516" data-end="537">Model initialization:</p>
<pre class="overflow-visible! px-0!" data-start="539" data-end="638"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">AutoModelForSequenceClassification</span><span>(</span><br><span>    </span><span class="ͼ11">num_labels</span><span class="ͼv">=</span><span class="ͼy">1</span><span>,</span><br><span>    </span><span class="ͼ11">problem_type</span><span class="ͼv">=</span><span class="ͼz">"regression"</span><br><span>)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="640" data-end="723">The model is configured as a regression network rather than a classification model.</p>
<hr data-start="725" data-end="728">
<h1 data-section-id="1nk80wi" data-start="730" data-end="746">Input Pipeline</h1>
<p data-start="748" data-end="789">The model receives paired textual inputs:</p>
<ol data-start="791" data-end="829">
<li data-section-id="1ohcd06" data-start="791" data-end="810">
Candidate Resume
</li>
<li data-section-id="5epfqw" data-start="811" data-end="829">
Job Description
</li>
</ol>
<p data-start="831" data-end="844">Input format:</p>
<pre class="overflow-visible! px-0!" data-start="846" data-end="895"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>&lt;resume_text&gt; [SEP] &lt;job_description&gt;</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="897" data-end="967">The <code data-start="901" data-end="908">[SEP]</code> token is used to split both sequences before tokenization.</p>
<hr data-start="969" data-end="972">
<h1 data-section-id="fxzihf" data-start="974" data-end="988">Tokenization</h1>
<p data-start="990" data-end="1000">Tokenizer:</p>
<pre class="overflow-visible! px-0!" data-start="1002" data-end="1066"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼ11">AutoTokenizer</span><span class="ͼv">.</span><span>from_pretrained(</span><span class="ͼz">"bert-base-uncased"</span><span>)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1068" data-end="1082">Configuration:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Parameter | Value
-- | --
Max Sequence Length | 512
Padding | max_length
Truncation | enabled

</div></div><!--EndFragment-->
</body>
</html>