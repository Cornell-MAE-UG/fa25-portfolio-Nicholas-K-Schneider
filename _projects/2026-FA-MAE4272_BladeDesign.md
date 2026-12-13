---
layout: project
title: MAE 4272 Wind Turbine Blade Design
description: Aerodynamic and structural blade design, MATLAB modeling, and experimental performance assessment.
technologies: [MATLAB, Fusion 360, Blade Element Momentum, Wind Tunnel Testing]
image: /assets/images/CAD_span.png
---

<style>
  /* Scoped to this project so the portfolio navigation and layout are unaffected. */
  .mae4272-project {
    --bg: #020617;
    --card: #111827;
    --accent: #38bdf8;
    --accent-soft: rgba(56, 189, 248, 0.1);
    --text-main: #e5e7eb;
    --text-muted: #9ca3af;
    --border-subtle: #1f2937;
    box-sizing: border-box;
    max-width: 960px;
    margin: 1.5rem auto;
    padding: 2.5rem clamp(1.25rem, 4vw, 3rem);
    background: linear-gradient(145deg, var(--bg), #020617);
    border: 1px solid var(--border-subtle);
    border-radius: 1.25rem;
    box-shadow: 0 30px 80px rgba(15, 23, 42, 0.65);
    color: var(--text-main);
    font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    line-height: 1.6;
  }
  .mae4272-project *, .mae4272-project *::before, .mae4272-project *::after {
    box-sizing: border-box;
  }
  .mae4272-project .project-header {
    border-bottom: 1px solid var(--border-subtle);
    padding: 0 0 1.5rem;
    margin: 0 0 1.5rem;
  }
  .mae4272-project h1 {
    margin: 0;
    font-size: clamp(1.65rem, 3vw, 2.2rem);
    line-height: 1.25;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: #f9fafb;
  }
  .mae4272-project .project-meta {
    margin-top: 0.6rem;
    font-size: 0.95rem;
    color: var(--text-muted);
  }
  .mae4272-project .badge-row {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: 0.75rem;
  }
  .mae4272-project .badge {
    font-size: 0.7rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    padding: 0.35rem 0.6rem;
    border-radius: 999px;
    border: 1px solid rgba(56, 189, 248, 0.22);
    background: var(--accent-soft);
    color: #e0f2fe;
  }
  .mae4272-project section {
    border: 1px solid var(--border-subtle);
    border-radius: 1rem;
    background: radial-gradient(circle at top left, rgba(56, 189, 248, 0.06), var(--card));
    padding: 1.5rem 1.4rem;
    margin: 0 0 1.25rem;
  }
  .mae4272-project section:last-child { margin-bottom: 0; }
  .mae4272-project h2 {
    font-size: 1.1rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin: 0 0 0.85rem;
    color: #e5f3ff;
  }
  .mae4272-project h2 span {
    font-size: 0.78rem;
    color: var(--accent);
    margin-right: 0.5rem;
  }
  .mae4272-project p {
    font-size: 0.95rem;
    margin: 0;
    color: var(--text-main);
  }
  .mae4272-project figure {
    margin: 1rem 0 0;
    padding: 0.65rem;
    border: 1px solid #334155;
    border-radius: 0.75rem;
    background: rgba(15, 23, 42, 0.8);
  }
  .mae4272-project figure img {
    display: block;
    width: 100%;
    max-width: 100%;
    height: auto;
    max-height: 520px;
    object-fit: contain;
    border-radius: 0.5rem;
  }
  .mae4272-project figcaption {
    padding: 0.65rem 0.25rem 0.15rem;
    color: var(--text-muted);
    font-size: 0.82rem;
    line-height: 1.5;
    text-align: center;
  }
  .mae4272-project figcaption strong { color: #e5e7eb; }
  /* The front-matter image is the project-card thumbnail. Avoid a duplicate
     header image when the project layout uses the same convention as MAE 3270. */
  header img[src*="CAD_span.png"] { display: none !important; }
  @media (max-width: 720px) {
    .mae4272-project { padding: 1.35rem 1rem; }
    .mae4272-project section { padding: 1.15rem 1rem; }
  }
</style>

<article class="mae4272-project">
  <header class="project-header">
    <h1>Wind Turbine Blade Design &amp; Experimental Testing</h1>
    <p class="project-meta">Cornell University | MAE 4272 – Fluids and Heat Transfer Laboratory | Fall 2026</p>
    <div class="badge-row">
      <span class="badge">Aerodynamic Design</span>
      <span class="badge">MATLAB</span>
      <span class="badge">Structural Analysis</span>
      <span class="badge">Fusion 360</span>
      <span class="badge">Wind Tunnel Testing</span>
    </div>
  </header>

  <section id="project-overview-and-design-process">
    <h2><span>01</span>Project Overview &amp; Design Process</h2>
    <p>A wind turbine blade was designed to maximize the production of mechanical shaft power at a fixed angular velocity, not to exceed 2000 RPM in a prescribed wind environment. A minimum factor of safety of 1.5 is enforced. A modified SG6043 airfoil, with variable pitch and chord, was implemented across 20 radial stations along the blade span. The Blade element momentum (BEM) and quasi-static structural models guided the design to uphold the constraints of a 6.00 in span and 2 in downstream axial extent.</p>
  </section>

  <section id="experimental-testing">
    <h2><span>02</span>Experimental Testing</h2>
    <p> The primary condition of 8 Hz sees the highest sampled power of 0.327 W occurring at 1615 RPM, from a nominal design of 1300 RPM, and F.O.S. of 18.56. The model over-predicts the measuredvalue by 154%, with a predicted 0.830 W. The model also underestimates the generating speed range. Sweeping through the torque brake loading, peak powers recorded of 0.182, 0.327 and 0.542 W occurred at mean wind velocities of 3.75, 4.31 and 4.91 m/s, respectively. This yields mechanical power coefficients of 5.08, 6.43 and 7.55%. The overall peak RPM exceeded the design speed limit of 2000 RPM. Within the limit, the highest recorded power was 0.511 W at 1815 RPM. The modeled blade elements operated below the smallest available polar Reynolds-number range. Four of 38 matches BEM did not converge, and the rotor required assisted startup at 10 Hz.</p>
    <figure>
      <img src="{{ '/assets/images/CAD_span.png' | relative_url }}" alt="Final Fusion 360 wind turbine blade showing spanwise chord taper and twist" loading="lazy" />
      <figcaption><strong>Figure 1.</strong> Final 20-station blade geometry incorporating spanwise chord taper and twist.</figcaption>
    </figure>
    <figure>
      <img src="{{ '/assets/images/02_Structural_safety_curves.png' | relative_url }}" alt="Structural factor of safety curves for the wind turbine blade" loading="lazy" />
      <figcaption><strong>Figure 2.</strong> <a href="{{ '/assets/images/02_Structural_safety_curves.pdf' | relative_url }}">Structural safety curves (PDF)</a></figcaption>
    </figure>
  </section>

  <section id="conclusion &amp; Future Iterations">
    <h2><span>03</span>Conclusion & Future Iterations</h2>
    <p>The design complied with given design restrictions, and sustained structural compliance within model calculations. Neither aerodynamic optimality or best fixed speed across the wind distribution was established. Obtaining representative low-Reynolds-number polars, improving BEM convergence, and characterizing friction should precede chord and pitch optimization.</p>
    <figure>
      <img src="{{ '/assets/images/assembled_rotor.jpg' | relative_url }}" alt="Assembled wind turbine rotor" loading="lazy" />
      <figcaption><strong>Figure 3.</strong> Assembled wind turbine rotor.</figcaption>
    </figure>
    <figure>
      <img src="{{ '/assets/images/01_Experimental_power_curves.png' | relative_url }}" alt="Experimental wind turbine power curves" loading="lazy" />
      <figcaption><strong>Figure 4.</strong> <a href="{{ '/assets/images/01_Experimental_power_curves.pdf' | relative_url }}">Experimental power curves (PDF)</a></figcaption>
    </figure>
  </section>

  <section id="individual-contributions">
    <h2><span>04</span>My Contributions</h2>
    <!-- Confirm that this paragraph accurately describes your personal contributions. -->
    <p> I contributed to the team by developing the MATLAB aerodynamic and structural solver that evaluated blade geometries, and aided in making design decisions based on these computational results. I contributed to the CAD development by creating the modeled blade, extruding the 20 cross-sections about their respective quater-chords. I also contributed to the wind tunnel testing, assessment of numerical discrepencies bewteen predictions and experimental measurements, and identifying future design iteration improvements.</p>
    
  </section>
</article>
