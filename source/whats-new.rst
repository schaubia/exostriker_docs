What's new
==========

Newest changes first. Each item links to the page that describes it.

0.97.2 – 0.99.3: code changes documented since the 0.97.1 manual update
-----------------------------------------------------------------------

* **0.99.3** – The native joint Fortran fit also includes Hipparcos/Gaia absolute astrometry, and mixed dynamics (some planets N-body, others Keplerian) for RV and absolute astrometry. See :doc:`timing-astrometry`, :doc:`gui`, :doc:`rvtran` and :doc:`api`.
* **0.99.3** – New **Fixed astrometric noise** box on **Astrometry → Hipparcos/Gaia** (error scale, jitter and Gaia transit noise; fixed, not fitted), and new ``fit.astrometry_backend`` / ``fit.ast_extras`` settings. See :doc:`timing-astrometry`, :doc:`tab-data` and :doc:`api`.
* **0.99.3** – **Master time out [s]** stops a whole optimizer run after its wall-clock limit and keeps the previous fit; **Dyn./Kep. model interrupt [s]** also limit each native joint stage. See :doc:`gui`, :doc:`fortran-optimization` and :doc:`troubleshooting`.
* **0.99.3** – Starting values outside an enabled Jeffreys prior get their own message; wider hard limits do not override the prior. See :doc:`troubleshooting`.
* **0.99.3** – With coplanar inclinations the reference planet is by default the innermost one; new sessions use the ``standard`` Jacobi convention; coplanar or ``ttvfast`` N-body RV fits with a **Mix** prior use SciPy when the native joint fit supports the setup. See :doc:`gui`, :doc:`api` and :doc:`fortran-optimization`.
* **0.99.3** – Timing-only fits use the orbital epoch (when not zero) as the element epoch. See :doc:`rvtran`.
* **0.99.3** – **MAD** uncertainties are now the median absolute deviation. See :doc:`otbfpu`.
* **0.99.3** – Kepler/K2 FITS light curves take their time offset from the ``BJDREFI``/``BJDREFF`` header keywords. See :doc:`transit`.
* **0.99.01** – A starting-value check stops optimization and sampling runs when a free parameter is outside its limits and names the parameter. See :doc:`troubleshooting`.
* **0.99.01** – Gaussian priors on angular parameters are wrapped on the circle, and angular limits spanning exactly 360 degrees are periodic. See :doc:`tab-priors`.
* **0.99.01** – Fit statistics list **Relative astrometry**, **Gaia astrometry** and **Hipparcos astrometry** separately. See :doc:`otbfpu`.
* **0.99.01** – A plain RV-only ``fit.fitting()`` with a **Mix** inclination prior now uses the established Fortran RV optimizers; the GUI fit sequence and ``fit.fit_native()`` still use SciPy. See :doc:`api` and :doc:`fortran-optimization`.
* **0.99.01** – Transit GP kernels (SHO, dSHO, Rot.) have labelled **Link to RV GP** checkboxes; a link works when the RV and transit GP use the same kernel and disables the linked RV parameter. See :doc:`tab-gp`.
* **0.99.0** – New ``fit.set_absolute_astrometry_planets()`` selects which planets contribute to the Hipparcos/Gaia astrometry. See :doc:`api`.
* **0.99.0** – Relative astrometry x/y files in arcseconds are described with the header ``# relative_astrometry format=xy units=arcsec``. See :doc:`timing-astrometry`.
* **0.98.9** – Astrometry plot options: the **O−C subpanel** checkbox is gone; an
  **O−C [mas]** panel is always shown with **plot RA/Dec**, now also for imaging.
  New **Show North / East (relative and absolute)**, **Imaging: lock aspect
  ratio** is on by default, and Shift + left-drag shifts the phase of the
  **Astr. Hipp/Gaia** phased plot. See :doc:`timing-astrometry`.
* **0.98.9** – New **Runtime timeout [s]** for orbital evolution (on by default,
  1000 s). See :doc:`stability`.
* **0.98.8** – New **Mix** inclination-prior sub-tab for each planet in
  **Limits and Priors** (sin(i) or uniform cos(i), in degrees). Fits with an
  active Mix prior use the SciPy optimizer instead of the native Fortran one.
  See :doc:`tab-priors`, :doc:`fortran-optimization` and :doc:`otbfpu`.
* **0.98.7** – **MCMC walkers** and **Live points** are now absolute counts
  (defaults 100 and 1000); old sessions keep the factor mode. The fit statistics
  also show **lnL + ln prior**. See :doc:`otbfpu` and :doc:`api`.
* **0.98.7** – New **Astrometric periodograms** window, opened with the
  **Peridogram** button in **Astr. Hipp/Gaia**. See :doc:`timing-astrometry` and
  :doc:`tab-plots`.
* **0.98.7b** – Leaving one of the RV model plotting-range fields redraws the RV
  model without refitting. See :doc:`rvtran`.
* **0.98.0** – **Run orb. evol** runs an independent simulation; its button
  shows **Stop simulation**. See :doc:`stability` and :doc:`gui`.
* **0.98.0** – **Astrometry → Relative / Imaging**: ``sep_pa`` files, an optional
  6th correlation column, **Imaging-only parallax [mas]**, and relative (imaging)
  astrometry in the native joint fit. See :doc:`timing-astrometry` and :doc:`api`.
* **0.97.6 – 0.98.0** – Renamed tabs: **Plot opt. → Astrometry** and
  **Astr. img.**; new astrometry plot options (**Show phased plots**,
  **O−C subpanel**, **Gaia + Hipparcos**, **Imaging: lock aspect ratio**).
  See :doc:`tab-appearance`, :doc:`tab-plots` and :doc:`timing-astrometry`.
* **0.97.5** – Cornerplots take stellar inputs for derived mass, semi-major axis
  and radius. See :doc:`helper-windows`.
* **0.97.5** – **TTV → TDVs** is now **Transit Depths**; astrometric
  parametrisation (**Standard** / **Cartesian**) and **Abs. Radial Velocity**;
  the phased RV plot has a period slider (±10%, 0.1-day steps); the xterm tab has
  a **README** button. See :doc:`tab-plots`, :doc:`timing-astrometry`,
  :doc:`gui` and :doc:`tab-tools`.

0.97.1: manual update by Trifon Trifonov
----------------------------------------

The manual now includes a :doc:`tab-by-tab full-window gallery <tab-gallery>`
and a :doc:`QSO-mode check <qso-mode>`, alongside the shorter
:doc:`screenshots` introduction. Figures are empty GUI placeholders with brief annotations, awaiting real
examples supplied by the author. They keep the plots, open settings and dataset
panels in context; no observation data or fitted examples are invented.

Activity diagnostics and coupled models
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **Plot opt. → Activity** now follows the RV/transit Size, Alpha, Symbol and
  Color controls, with the same pickers. It also holds activity-model styling
  and the moved correlation axis-label, color, error-bar and regression controls.
* Both activity time series and correlation plots have **Go to plot options**
  and **Cross hair** controls. The time series also has **Legend**.
* Independent time-series and GLS **o-c** checkboxes use the initialized activity
  mean, including selected cycle/GP contributions. Without a model they subtract
  the data mean. They never change the uploaded observations.
* **Edit → Edit file names → Activity** updates display names throughout the
  selectors, legends and GP/cycle forms. The current correlation pair is retained.
* The :doc:`joint activity GP <activity>` conditions RVs and selected indicators
  together in time. Existing kernel parameters and priors are shared; per-index
  responses and nuisance parameters expose their own bounds/priors. Unsupported
  derivative responses are disabled for the selected kernel.
* **Joint act.+ RV Magnetic cycle proxy (sine)** is an intrinsic deterministic
  mean outside celerite. Choose cycle indicators independently of the GP. Its
  period is shared; each activity index can have an independent phase offset
  relative to the RV cycle. Zero/fixed offsets preserve the earlier shared-phase
  behavior. Fit checkboxes precede values; uncertainties are labels beside them.
* RHK-prime-scale values remain representable in the numeric controls. Ordinary
  uncertainty labels use ``+/- 0.000``; tiny nonzero uncertainties use scientific
  notation. Stored errors retain full precision and accept inference errors
  from sampling or SciPy when available.

Fitting and interpretation
~~~~~~~~~~~~~~~~~~~~~~~~~~

**Adopt best P** transfers the GLS/MLP sine period, amplitude and orbital phase
into the first free planet slot and evaluates the model without launching an
optimization. See :doc:`rvs` for the sine-to-circular-orbit convention.
**Print info** opens at a useful report size, fits within the screen, and retains
manual resizing.

Native **LM** and **Simplex** options, their defaults, fit-object persistence,
and supported prior behavior are documented in :doc:`fortran-optimization`.
Enabled priors enter inference, while reported **lnL** remains the data log
likelihood without prior density. Initialization validates bounds too.

Transit density mode uses the stellar-density bounds/priors under
**Limits and Priors → Stellar**, and labels density as density instead of
``a/R_star``. RV data take priority when choosing an automatic common epoch;
transit-only initialization uses the transit data. RV model plotting respects
its point-count and before/after-data controls in joint models. See
:doc:`rvtran` and :doc:`troubleshooting`.

The ExTRA :doc:`absolute-astrometry workflow <timing-astrometry>` has independent
Hipparcos and Gaia **Fit** checkboxes: fit either mission or both, with all
fitted planets contributing to the stellar motion. Unchecked missions remain
available for inspection but do not enter the likelihood or observation counts.

QSO presentation
~~~~~~~~~~~~~~~~

``-QSO`` keeps its existing GP, sine and quasar/test-data workflows. New
stellar-activity coupling, magnetic-cycle, transit and astrometric entry points
are hidden. Generic diagnostic styling and correlation tools remain shared.
See :doc:`qso-mode` for the actual launch screenshot and visibility conventions.
