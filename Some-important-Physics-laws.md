<html>
<body>
<!--StartFragment--><p data-start="37" data-end="315" class="">For <strong data-start="41" data-end="67">low-field portable MRI</strong>, you’re usually designing <strong data-start="94" data-end="114">permanent magnet</strong> or <strong data-start="118" data-end="156">low-power resistive electromagnets</strong> (rarely superconducting). The design priorities shift toward <em data-start="218" data-end="272">field uniformity, weight, cost, and power efficiency</em>, rather than just brute force B₀ strength.</p>
<p data-start="317" data-end="369" class="">Here’s the <strong data-start="328" data-end="368">specific physics you should focus on</strong>:</p>
<hr data-start="371" data-end="374" class="">
<h2 data-start="376" data-end="443" class="">🔥 <strong data-start="382" data-end="443">Key Physics Laws for Low-Field Portable MRI Magnet Design</strong></h2>
<h3 data-start="445" data-end="489" class="">1️⃣ <strong data-start="453" data-end="487">Ampère’s Law &amp; Biot–Savart Law</strong></h3>
<p data-start="490" data-end="761" class="">Still your bread and butter for calculating how current loops or permanent magnets generate magnetic fields.<br data-start="598" data-end="601">
👉 For <em data-start="608" data-end="634">resistive electromagnets</em> → Ampère’s Law to relate coil current to field.<br data-start="682" data-end="685">
👉 For <em data-start="692" data-end="711">permanent magnets</em> → Use Biot–Savart + magnetic material properties.</p>
<hr data-start="763" data-end="766" class="">
<h3 data-start="768" data-end="807" class="">2️⃣ <strong data-start="776" data-end="805">Gauss’s Law for Magnetism</strong></h3>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">∇</mi><mo>⋅</mo><mover accent="true"><mi>B</mi><mo>⃗</mo></mover><mo>=</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">\nabla \cdot \vec{B} = 0</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord">∇</span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord accent"><span class="vlist-t"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">B</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="overlay"><svg xmlns="http://www.w3.org/2000/svg" width="0.471em" height="0.714em" viewBox="0 0 471 714" preserveAspectRatio="xMinYMin"><path d="M377 20c0-5.333 1.833-10 5.5-14S391 0 397 0c4.667 0 8.667 1.667 12 5
3.333 2.667 6.667 9 10 19 6.667 24.667 20.333 43.667 41 57 7.333 4.667 11
10.667 11 18 0 6-1 10-3 12s-6.667 5-14 9c-28.667 14.667-53.667 35.667-75 63
-1.333 1.333-3.167 3.5-5.5 6.5s-4 4.833-5 5.5c-1 .667-2.5 1.333-4.5 2s-4.333 1
-7 1c-4.667 0-9.167-1.833-13.5-5.5S337 184 337 178c0-12.667 15.667-32.333 47-59
H213l-171-1c-8.667-6-13-12.333-13-19 0-4.667 4.333-11.333 13-20h359
c-16-25.333-24-45-24-59z"></path></svg></span></span></span></span></span></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">0</span></span></span></span></span>
<p data-start="841" data-end="958" class="">Helps ensure that your magnetic design produces a <em data-start="891" data-end="905">closed field</em> and avoids unwanted field gradients or stray fields.</p>
<hr data-start="960" data-end="963" class="">
<h3 data-start="965" data-end="1016" class="">3️⃣ <strong data-start="973" data-end="1014">Laplace’s Equation &amp; Potential Theory</strong></h3>
<p data-start="1017" data-end="1103" class="">For <strong data-start="1021" data-end="1052">designing field homogeneity</strong>. In magnetostatics, in regions with no currents:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msup><mi mathvariant="normal">∇</mi><mn>2</mn></msup><mi mathvariant="normal">Φ</mi><mo>=</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">\nabla^2 \Phi = 0</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord"><span class="mord">∇</span><span class="msupsub"><span class="vlist-t"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">2</span></span></span></span></span></span></span></span><span class="mord">Φ</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord">0</span></span></span></span></span>
<p data-start="1130" data-end="1262" class="">where Φ is the magnetic scalar potential.<br data-start="1171" data-end="1174">
👉 <strong data-start="1177" data-end="1224">Shim design and optimizing field uniformity</strong> relies on solutions to this equation.</p>
<hr data-start="1264" data-end="1267" class="">
<h3 data-start="1269" data-end="1322" class="">4️⃣ <strong data-start="1277" data-end="1320">Magnetic Circuit Laws (Hopkinson’s Law)</strong></h3>
<p data-start="1323" data-end="1369" class="">Analogous to Ohm’s law for magnetic systems:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi mathvariant="normal">Φ</mi><mo>=</mo><mfrac><mi>F</mi><mi mathvariant="script">R</mi></mfrac></mrow><annotation encoding="application/x-tex">\Phi = \frac{F}{\mathcal{R}}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord">Φ</span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord"><span class="mopen nulldelimiter"></span><span class="mfrac"><span class="vlist-t vlist-t2"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord"><span class="mord mathcal">R</span></span></span><span><span class="pstrut"></span><span class="frac-line"></span></span><span><span class="pstrut"></span><span class="mord"><span class="mord mathnormal">F</span></span></span></span><span class="vlist-s">​</span></span><span class="vlist-r"><span class="vlist"><span></span></span></span></span></span><span class="mclose nulldelimiter"></span></span></span></span></span></span>
<p data-start="1407" data-end="1594" class="">Where Φ = magnetic flux, F = magnetomotive force (MMF), and 𝓡 = magnetic reluctance.<br data-start="1492" data-end="1495">
👉 <strong data-start="1498" data-end="1537">Crucial for permanent magnet design</strong>—optimizing magnet size, material, and return yoke paths.</p>
<hr data-start="1596" data-end="1599" class="">
<h3 data-start="1601" data-end="1648" class="">5️⃣ <strong data-start="1609" data-end="1646">Lorentz Force (Mechanical Stress)</strong></h3>
<p data-start="1649" data-end="1730" class="">Even at low fields, coils and ferromagnetic parts experience forces and torque:</p>
<span class="katex-display"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mover accent="true"><mi>F</mi><mo>⃗</mo></mover><mo>=</mo><mi>I</mi><mo>⋅</mo><mover accent="true"><mi>L</mi><mo>⃗</mo></mover><mo>×</mo><mover accent="true"><mi>B</mi><mo>⃗</mo></mover></mrow><annotation encoding="application/x-tex">\vec{F} = I \cdot \vec{L} \times \vec{B}</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut"></span><span class="mord accent"><span class="vlist-t"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">F</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="overlay"><svg xmlns="http://www.w3.org/2000/svg" width="0.471em" height="0.714em" viewBox="0 0 471 714" preserveAspectRatio="xMinYMin"><path d="M377 20c0-5.333 1.833-10 5.5-14S391 0 397 0c4.667 0 8.667 1.667 12 5
3.333 2.667 6.667 9 10 19 6.667 24.667 20.333 43.667 41 57 7.333 4.667 11
10.667 11 18 0 6-1 10-3 12s-6.667 5-14 9c-28.667 14.667-53.667 35.667-75 63
-1.333 1.333-3.167 3.5-5.5 6.5s-4 4.833-5 5.5c-1 .667-2.5 1.333-4.5 2s-4.333 1
-7 1c-4.667 0-9.167-1.833-13.5-5.5S337 184 337 178c0-12.667 15.667-32.333 47-59
H213l-171-1c-8.667-6-13-12.333-13-19 0-4.667 4.333-11.333 13-20h359
c-16-25.333-24-45-24-59z"></path></svg></span></span></span></span></span></span></span><span class="mspace"></span><span class="mrel">=</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord mathnormal">I</span><span class="mspace"></span><span class="mbin">⋅</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord accent"><span class="vlist-t"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">L</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="overlay"><svg xmlns="http://www.w3.org/2000/svg" width="0.471em" height="0.714em" viewBox="0 0 471 714" preserveAspectRatio="xMinYMin"><path d="M377 20c0-5.333 1.833-10 5.5-14S391 0 397 0c4.667 0 8.667 1.667 12 5
3.333 2.667 6.667 9 10 19 6.667 24.667 20.333 43.667 41 57 7.333 4.667 11
10.667 11 18 0 6-1 10-3 12s-6.667 5-14 9c-28.667 14.667-53.667 35.667-75 63
-1.333 1.333-3.167 3.5-5.5 6.5s-4 4.833-5 5.5c-1 .667-2.5 1.333-4.5 2s-4.333 1
-7 1c-4.667 0-9.167-1.833-13.5-5.5S337 184 337 178c0-12.667 15.667-32.333 47-59
H213l-171-1c-8.667-6-13-12.333-13-19 0-4.667 4.333-11.333 13-20h359
c-16-25.333-24-45-24-59z"></path></svg></span></span></span></span></span></span></span><span class="mspace"></span><span class="mbin">×</span><span class="mspace"></span></span><span class="base"><span class="strut"></span><span class="mord accent"><span class="vlist-t"><span class="vlist-r"><span class="vlist"><span><span class="pstrut"></span><span class="mord mathnormal">B</span></span><span><span class="pstrut"></span><span class="accent-body"><span class="overlay"><svg xmlns="http://www.w3.org/2000/svg" width="0.471em" height="0.714em" viewBox="0 0 471 714" preserveAspectRatio="xMinYMin"><path d="M377 20c0-5.333 1.833-10 5.5-14S391 0 397 0c4.667 0 8.667 1.667 12 5
3.333 2.667 6.667 9 10 19 6.667 24.667 20.333 43.667 41 57 7.333 4.667 11
10.667 11 18 0 6-1 10-3 12s-6.667 5-14 9c-28.667 14.667-53.667 35.667-75 63
-1.333 1.333-3.167 3.5-5.5 6.5s-4 4.833-5 5.5c-1 .667-2.5 1.333-4.5 2s-4.333 1
-7 1c-4.667 0-9.167-1.833-13.5-5.5S337 184 337 178c0-12.667 15.667-32.333 47-59
H213l-171-1c-8.667-6-13-12.333-13-19 0-4.667 4.333-11.333 13-20h359
c-16-25.333-24-45-24-59z"></path></svg></span></span></span></span></span></span></span></span></span></span></span>
<p data-start="1780" data-end="1838" class="">👉 Important for ensuring mechanical stability and safety.</p>
<hr data-start="1840" data-end="1843" class="">
<h3 data-start="1845" data-end="1890" class="">6️⃣ <strong data-start="1853" data-end="1888">Demagnetization &amp; Fringe Fields</strong></h3>
<p data-start="1891" data-end="2118" class="">Understanding how the geometry of your magnets leads to <strong data-start="1947" data-end="1971">demagnetizing fields</strong> and how to <strong data-start="1983" data-end="2009">minimize fringe fields</strong>—important for safety and shielding (especially in portable systems used near other electronics or patients).</p>
<hr data-start="2120" data-end="2123" class="">
<h3 data-start="2125" data-end="2189" class="">7️⃣ <strong data-start="2133" data-end="2187">Material Science: Magnetic Hysteresis &amp; Saturation</strong></h3>
<p data-start="2190" data-end="2373" class="">If using ferromagnetic materials (iron yokes, shields, etc.), know the hysteresis curve and saturation point.<br data-start="2299" data-end="2302">
👉 Prevents distortion of your B₀ field due to material nonlinearities.</p>
<hr data-start="2375" data-end="2378" class="">
<h2 data-start="2380" data-end="2439" class="">🧠 <strong data-start="2386" data-end="2439">Special Considerations for Low-Field Portable MRI</strong></h2>
<ul data-start="2440" data-end="2905">
<li data-start="2440" data-end="2564" class="">
<p data-start="2442" data-end="2564" class=""><strong data-start="2442" data-end="2486">Field Strength vs. Homogeneity Trade-off</strong><br data-start="2486" data-end="2489">
Lower field = harder to maintain homogeneity → careful optimization needed.</p>
</li>
<li data-start="2566" data-end="2748" class="">
<p data-start="2568" data-end="2748" class=""><strong data-start="2568" data-end="2599">Weight and Size Constraints</strong><br data-start="2599" data-end="2602">
Physics of scaling laws: field strength often scales poorly with volume reduction → permanent magnet arrangements like Halbach arrays are popular.</p>
</li>
<li data-start="2750" data-end="2905" class="">
<p data-start="2752" data-end="2905" class=""><strong data-start="2752" data-end="2798">Thermal Management (for resistive magnets)</strong><br data-start="2798" data-end="2801">
Ohm’s law and thermal equations—designing for minimal power dissipation and safe operating temperatures.</p>
</li>
</ul>
<hr data-start="2907" data-end="2910" class="">
<h2 data-start="2912" data-end="2955" class=""><strong data-start="2915" data-end="2955">Most Important Design Laws (Summary)</strong></h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Purpose | Key Laws/Principles
-- | --
Generating B₀ Field | Ampère’s Law, Biot–Savart Law
Field Uniformity | Gauss’s Law, Laplace’s Equation
Mechanical Forces | Lorentz Force Law
Magnetic Material Design | Hopkinson’s Law, Hysteresis, Saturation
Safety (Stray Fields) | Demagnetization Principles

</div></div><!--EndFragment-->
</body>
</html>