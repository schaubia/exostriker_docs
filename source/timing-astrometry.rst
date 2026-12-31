Timing, durations and astrometry
================================

See :doc:`screenshots` for annotated full-window views of the relevant panels.

Transit timings
---------------

**TTVs** assigns each file to an included planet and enables its measurements.
The text format is ``N mid_time sigma_time`` with time/error in days::

   # N    BJD           sigma_days
   1      2458000.5     0.0022
   2      2458020.5     0.0023
   4      2458060.5     0.0021

Numbers are **one-based model conjunction numbers** from the configured search
start. Keep gaps for missing transits; do not renumber N=4 as N=3. Set the epoch
slightly before the first modeled event and **End of Model** beyond the last
observation. In RV+TTV, uncheck **first RV** under **Model opt. → Models → RV Model**
when entering a specific epoch. Include perturbing planets even without their
own measured transit times. Convert minutes to days by dividing by 1440.

Optional columns 4–7 are the depth observable, its error, duration in days and
its error. **Check the backend convention before preparing these columns.**
The current native joint duration/depth path preserves a legacy definition:
duration is an instantaneous straight-chord T14 estimate and its so-called
"depth" prediction is the uniform-disk mid-transit **flux**, 1 minus blocked
fraction. It is not a fractional flux loss and does not include limb darkening,
dilution or finite-exposure averaging. Do not copy an ordinary fitted transit
depth into that column without the appropriate conversion. Some offline help
still calls this fractional depth; the native joint implementation's convention
takes precedence. Omit these columns for a timing-only analysis.

Enable timing/duration/depth components deliberately. Supply the required stellar
density and radius ratio for summary observables. Initialize and inspect **TTVs**,
**Transit Depths** and **Transit Durations**, then fit using an appropriate backend. Reduce the integration step
and compare predicted times to the measurement errors. Missing model events can
signal a wrong epoch, numbering, planet assignment or non-transiting geometry.
The dedicated native timing evaluator and plot selector are described in :doc:`api`.

Astrometry
----------

**Astrometry → Relative / Imaging** loads relative measurements with five columns:
``BJD x sigma_x y sigma_y``. Supply coordinates and errors in a consistent
angular unit and sky convention. Specify planet assignment and dataset use.
x and y are companion-minus-primary east (Delta RA cos Dec) and north, in mas.
An optional sixth column gives their correlation coefficient.
Separation/position-angle files are also accepted when the header contains
``# relative_astrometry format=sep_pa units=arcsec`` (units may be mas or
arcsec; PA is measured north through east). Do not mix conventions without
converting them.
For x/y positions in arcseconds, start the file with
``# relative_astrometry format=xy units=arcsec`` (columns: BJD, east, sigma east,
north, sigma north, in arcsec). Both coordinates and their uncertainties are
converted to mas on import, so plots still show mas. Without a units header, mas
is assumed. Reload the dataset after adding or changing its header.

Set the positive **Imaging-only parallax [mas]** in the imaging panel, or give
``# parallax_mas`` in the file header. It is fixed during imaging-only fits;
when Hipparcos/Gaia astrometry is also enabled, imaging uses the selected
catalogue parallax plus the fitted parallax correction.

**Hipparcos/Gaia** supplies the absolute-astrometry workflow, with its own mission
inputs and stellar reference parameters in **Astrom. param.**. Match reference
epochs, parallax, proper motion and the input catalog/scan conventions. Absolute
astrometry measures stellar/photocentre motion; imaging usually measures relative
companion position. They require different physical interpretations.

The **Fit** checkbox beside each Hipparcos/Gaia input controls whether that
mission contributes to the likelihood. Select Hipparcos alone, Gaia alone,
or both. All fitted planets contribute to the stellar motion for either
mission; the hidden legacy planet selector does not restrict the model.
Unchecked datasets can remain loaded and displayed, but are excluded from
the fit score and the observation counts used for AIC/BIC and statistics.
Choices are saved with the session. New imports are enabled by default;
older sessions initially retain all previously used absolute datasets.

The **Fixed astrometric noise** box on **Astrometry → Hipparcos/Gaia** sets
optional noise terms for each mission; they apply to all loaded datasets of
that mission. **Error scale λ** multiplies the reported errors (default 1).
**Jitter s [mas]** is added in quadrature (default 0). **Transit sT [mas]**,
for Gaia only, is an offset shared within a transit, that is, by measurements
with gaps of at most 0.2 days between consecutive times (default 0). These
values are fixed: they are not optimized or sampled.

The astrometric parameters are grouped under **Astrometric parameters**. The
**Astrometric parametrisation** selector offers two radio buttons,
**Standard** (selected by default) and **Cartesian**. The
**Abs. Radial Velocity [km/s]** field is the systemic stellar radial velocity;
its tooltip says it is the systemic stellar radial velocity in km/s for
Cartesian fits with Hipparcos, Gaia, or both, and that Standard fits ignore it.

.. todo:: Ask the developer what the **Cartesian** parametrisation means and how
   to choose between it and **Standard**. One fit-checkbox tooltip still says
   "Prepared for the upcoming ExTRA interface".

Use **Astr.** or **RV+Astr.**, initialize and inspect absolute and imaging plots,
then fit. With **Fortran (internal opt.)**, the native joint fit includes
relative (imaging) astrometry and Hipparcos/Gaia absolute astrometry. Some
settings are not supported natively and use the SciPy path, for example
**Transit sT** above zero, the optional sky acceleration (:doc:`api`), the
legacy astrometry backend, Gaussian processes, GR and apsidal precession (see
:doc:`rvtran`). A zero-companion astrometric baseline
can be useful before introducing orbital motion.

Astrometry plot options (**Plot opt.**): **Show phased plots** folds RA/Dec
data, model, residuals and bins using the selected planet (otherwise it shows
BJD). When **plot RA/Dec** is checked, an **O−C [mas]** panel (observed minus
computed) is always shown below the RA/Dec-against-time plot, in
**Astr. Hipp/Gaia** and in the imaging plots. **Gaia + Hipparcos** overlays
both missions and their models, independent of the **Fit** checkboxes.
**Imaging: lock aspect ratio** (checked by default) keeps equal RA and Dec
scales (1:1) in imaging sky-plane plots. **Show North / East (relative and
absolute)** (checked by default) marks the north and east directions on the
relative and absolute astrometry sky-plane plots; it is hidden when plotting
coordinates against time. In the phased RA/Dec plot of **Astr. Hipp/Gaia**
(with **plot RA/Dec** and **Show phased plots** checked), hold Shift and drag
with the left mouse button to shift the phase; the plot updates when you
release the button, and ordinary pan and zoom still work.

The **Peridogram** button (spelled this way in the application) in the
**Astr. Hipp/Gaia** tab opens the **Astrometric
periodograms** window, a circular likelihood search of the selected
Hipparcos/Gaia scans. Choose the residual source (**Catalogue** or
**Model O−C**), the datasets, the **Baseline (per dataset)** correction,
**Minimum period [days]**, **Maximum period [days]**, **Frequency
oversampling** and **Power normalization** (**Δ ln L** or **Δ χ² / χ²
baseline**). The display can be **Combined**, **RA**, **Dec** or **All three**;
optional overlays are **FAP bounds**, **Sampling window** and **Log period**.
Use **Run periodogram**, **Cancel**, **Export CSV…** and **Close**; **README**
describes the method (Delisle & Ségransan 2022, A&A 667, A172). Only circular
orbits are searched; existing orbits stay fixed and the session is unchanged.

The active ExTRA low-level ``astrometry.orbit`` interface uses radians, days and
mas, with east (RA*) then north output. GUI angles are in degrees. Stellar-reflex
and relative-orbit sign/node conventions require conversion; do not pass a GUI
orbital row directly to low-level ExTRA on the assumption they are identical.
The checkout's ``docs/EXTRA_CONVENTIONS_AUDIT.md`` records the tested mapping and
its limits. Verify predictions against a known orientation before scientific use.
