# Changelog

## v1.0.3 (2026-12-08)

Windows executable. **The user manual wil be included soon**: Help → User Manual in any Studio opens it, and the file is `_internal\docs\PLS_User_Manual.pdf` in the unzipped folder. Public build engines are unchanged: DeLTA and SIGMA only (no CONTIN / POSFIT).

This release follows a full review of the v1.0.2 code. **Several fixes change the numbers the program reports. Do not mix values from v1.0.2 and v1.0.3 in one series: analyse the series again.**

### Read first: results that change

| Studio | What changes | What to do |
|---|---|---|
| DBStudio | S and W (windows centred on the peak; new default Integration Method). S-Err about 1.8 times smaller, W-Err about 1.2 times smaller, R-Err about 1.5 times larger | Re-analyse series that are compared with each other, all with the same Integration Method |
| DBStudio | `.Spe` channel numbers drop by 1; the calibration offset rises by one gain | Nothing: S and W do not depend on the offset |
| CDBStudio | Every 1D spectrum shifts by its old centring error (0.2 mrad on our example); ratio error bars; slice calibrations; spectra extracted with a fitted 2D background | Extract again; rebuild slice folders from the list-mode files |
| PALStudio | T0 is about half a rebinned channel lower; intensities refer to infinite time; background and long components at low counts per channel | A T0 or FWHM fitted by v1.0.2 and used as a fixed value: fit it once more |
| VEPStudio | Fits that include low energies on a layer much thicker than the implantation depth | Fit again |

The program's own files (recent projects, Makhov library, estimator materials) now live in `%APPDATA%\PLS2026`. Existing files are copied there once.

### DBStudio
- S, W and asymmetry windows are centred on the peak. With "Linear Apportionment" they sat half a channel below the peak centre: S +0.0003 at 0.100 keV/ch, S +0.002 to +0.0035 at 0.245 keV/ch; the asymmetry of a symmetric peak is 1.00 instead of 0.89 to 0.97.
- New default Integration Method "Cubic Spline (Count-Conserving)". On a Gaussian 511 keV line at 0.245 keV/ch it reproduces S to better than 0.001 % and W to 0.01 %; "Linear Apportionment" is off by up to -0.47 % (S) and +3.6 % (W), "Quadratic Spline" by -0.16 % and +1.4 %. Both older methods stay available and unchanged; projects and templates keep the method they were saved with.
- Error bars describe the real counting scatter: S-Err about 1.8 times smaller, W-Err about 1.2 times smaller, R-Err about 1.5 times larger. They now match the scatter of repeated measurements. Anything weighted by S-Err changes with them (the chi-square of a VEPStudio fit of the same data rises by about 3 times).
- `.Spe` files: the channel-range line is no longer read as channel 0. A negative value in a spectrum file is read as 0 (it was dropped, which shifted all later channels).
- Auto-Track picks calibration peaks by significance. A spectrum whose second calibration peak is not established fails calibration instead of calibrating on noise; a doubtful calibration turns the status label orange ("CHECK: see log").
- FWHM comes only from a gamma line with real area (1274.53, 1332.5, 1173.2 keV, then other calibration lines), never from the 511 keV line. Spectra without such a line report no FWHM (status `NO_FWHM_PEAK`).
- An empty background window gives the status `BG_WINDOW` instead of a normal-looking result with no background subtracted.
- Live monitor: every file is calibrated and measured on its own, so the gain, offset and asymmetry tracks and their alarms show real values. Half-written files are not analysed. The live monitor no longer changes the main window's result.
- Batch: results stay with their files (after a manual re-fit of a failed file, kept rows could take the assigned value of another file). New Excel column `Folder`; two files of the same name in different folders are separate rows. Status flags no longer accumulate. Blank-spectrum subtraction is kept in a manual re-fit.
- Loading a spectrum drops the previous result (Export wrote the S and W of the previous file next to the new counts). Live, real and dead time belong to the analysed file.
- Ctrl+S saves the project. The e-mail password is saved in the project only if you tick the new box for it.
- Removed: the entry "Skip Headers" (the reader finds the first data line).

### CDBStudio
- The spectrum is centred correctly. On our example the symmetry centre was off by 0.23 mrad and scattered by 0.29 mrad between repeats; it is now good to a few 0.001 mrad. The batch column "True Zero Drift" shows real drift instead of noise.
- "ADC Oversampled Smearing" draws every event on its own. With a 2D background mode, v1.0.2 drew one position per pixel, which put 3.4 % noise per bin into the spectrum; two extractions now differ by 0.04 % per bin in the peak at 10 iterations.
- "Geometric Area Fraction" is exact: each detector keeps its own gain, pixels cut by the edge of the energy window are cut exactly, and no counts are lost at any Bin Width (the old routine lost 25.6 % at 0.01 keV on our example). Repeated extractions are identical.
- Fitted 2D backgrounds ("2D Erfc Step Background", "2D Erfc + Q2/Q4 Floor", "2D Residual Factorization") no longer change from one equivalent measurement to the next. The fit could use tails that are invisible outside the masked core but large under the peak; on our example the background under the peak varied by +/- 28 %, more than twice the counting error, and the error bars did not show it. The level under the peak remains an extrapolation across the mask.
- Error bars: `_1D.txt` files have a fourth column "Error", and ratio errors use it (about 12 % smaller in the peak without folding, 38 % smaller with folding, larger at the foot of the peak after a background subtraction). Files without the column are read as before.
- Slices: the singles spectrum that calibrates a slice covers the slice's own time window; with Auto-Calibration off, slices use the entered calibration. "Direct Ch1 Projection" with drift correction projects all slices, not only the first.
- Random Coincidence BG: matrices store their coincidence window and slices their own time span. If a selected background mode cannot be built, there is no spectrum (or the batch row reads "Failed") instead of unsubtracted data passed as a success.
- List-mode text files: flag words of 256 and above are seen (the flagged event was kept). A damaged line stops the build and names the line number.
- Save Ratio Curve writes the ratio of the curves now loaded (after a new extraction or a new reference it wrote the previous pair). The file is the unbinned ratio, as before.
- The list-mode Parquet cache becomes valid only when the whole source file was read; a cancelled parse used to leave a truncated cache that the next build took for the whole measurement. Caches from v1.0.2 are rebuilt once. Stop during the coincidence step discards the partial matrix.
- Projects keep the time slices with their calibrations, the singles spectra, the measuring time and the coincidence window. Text matrices keep their calibration.
- Faster: matrix build from text list files about 5 times, from the cache about 2 times, with 40 % less memory (100 million events per detector: 69 s -> 14.5 s); extraction with random smearing 11 s -> 0.6 s.
- Diagnostic PNGs are off by default (set `PLS_CDBS_DEBUG_PLOTS=1` to get them in `%LOCALAPPDATA%\PLS2026\debug_plots`).
- Smaller fixes: auto bin width below 0.05 keV/ch, the energy-window optimiser leaving the window on "Extracting...", batch extraction replacing the background map of the main window, an empty "Stacking Offset" box.

### PALStudio
- Intensities refer to infinite time in DeLTA, SIGMA and the generator. Nothing changes for lifetimes well below the window length; a 30 ns component in a 48.8 ns window reads 25 % where it read 21 %.
- T0 is the true time zero at every Bin Factor, and results no longer depend on Bin Factor: with the resolution fixed, a 120 ps lifetime read 126 / 173 / 320 ps at Bin Factor 1 / 8 / 32 and now reads 119 ps at all three.
- Poisson likelihood: spectra with a few counts per channel get an unbiased background and long component, and the reduced chi-square is close to 1 for a good fit at any count level.
- SIGMA stripping: a fixed component is entered as a percentage of the sample, a source component as a percentage of all counts; "Strip Fixed Discrete Components" is honoured; a fixed lifetime with free intensity works.
- Peak table of a lifetime distribution: a peak is listed when it holds at least 0.5 % of the distribution (long-lifetime components were left out because they are low and wide). Each row shows the dip to the next peak, and the new setting "Merge peaks if dip <" (%, 0 = never, the default) counts maxima with a shallow dip between them as one peak.
- 3-Gaussian resolution: shifts are fitted within the widest FWHM (they were clamped to 1 ps); G1 to G3 appear in the Excel summary and in batch rows.
- A fit that ends in a doubtful minimum is repeated from up to three other starting points. A parameter on a bound, or one the data cannot determine, shows "± n/a" instead of an uncertainty of 0.00.
- Ticking "Fix" on Background works (it made DeLTA fail). Global DE is reproducible and kept only if it beats the plain fit. A missing "IRF from file" stops SIGMA with a message. SIGMA settings are checked before the run, and only one continuum analysis runs at a time.
- Batch: a failed DeLTA fit gets no row and is listed at the end (it was stored with chi-square 0.0 and the entered guesses). Results stay with their files. "Export Fitting Result" describes the fit, not the entry fields. The output file is checked before the batch starts.
- Projects keep the SIGMA settings and the record of the last fit.

### VEPStudio
- Thick layers at low energy: for a layer much thicker than the implantation depth, the surface fraction dropped to exactly 0 below an energy that grew with the thickness (0.1 keV at 2 um, several keV at 100 um). It is now correct at every energy; all other results are identical.
- One undetermined parameter no longer removes every uncertainty. With every parameter fixed, the reduced chi-square is the real value, not 0.
- Low sample temperatures with positron affinities no longer stop the calculation. Zero or missing error bars are replaced for the fit, with a note in the log.
- Results keep their precision: values and uncertainties are shown with two significant digits of the uncertainty; the export writes full precision; a fixed parameter is not rewritten.
- Files: a DBStudio batch table loaded with Browse is read by column name and uses S-Corr / W-Corr when present; a file with energies 1, 2, 3 ... keV loads as written; text files with a title line and semicolon-separated files load; a column titled `dS` / `dW` is read as the error; CSV export no longer overwrites its own main table.
- Projects keep the uncertainties, the full-precision values and AIC / AICc / BIC. A legacy E0 in old projects and templates is converted with the first layer of the file being opened.
- A fit that finishes after new data were loaded is discarded. Run and Recovery name the entry that is not a number.

### Suite
- Closing with "Yes, save" keeps the window open if the project was not written. Closing the hub asks each open Studio first. Double-clicking a module button no longer opens two instances.
- Open Project checks the file first, then asks about unsaved changes, and only then replaces the current project.
- The source-intensity estimator keeps its custom materials (in the installed program they were lost at every start).
- Windows are never larger than the screen.
- Data Hub, DBS mode: the energy axis no longer depends on Bin Factor (at Bin Factor 4 the 511 keV line was drawn at 2044 keV). Viewer only.
- S-W analyzer: the window no longer slows down with use.

### User manual
- First release with the manual: install and first launch, the four Studios, shared tools, file formats, tutorials on the Example Data, a physics and algorithm appendix, troubleshooting, menu maps and a glossary. It describes v1.0.3 and is illustrated with 59 screenshots of the program.

### Packaging
- Release zip is the frozen `PLS2026` folder only (`PLS2026.exe` + `_internal`, which now holds the manual), built clean: the v1.0.2 zip contained ten scratch files of a test run. The program no longer writes scratch or settings files into its own folder.

### Known
- DBStudio projects and templates saved with "Linear Apportionment" or "Quadratic Spline" keep that method; select "Cubic Spline (Count-Conserving)" by hand to change them.
- CDBStudio: the level of a fitted 2D background under the peak depends on the mask width, and its accuracy is not in the error bars.
- PALStudio: the merge limit of the peak table is applied when the distribution is computed; to apply another limit, run the analysis again.

## v1.0.2 (2026-09-28)

Windows executable. The user manual is still not included (draft only). Help → User Manual looks for `docs/PLS_User_Manual.pdf` beside the program. Public build engines are unchanged: DeLTA and SIGMA only (no CONTIN / POSFIT).

### Source intensity estimator (PALStudio)
- The new estimator takes into account the absorption plus repeated sample-to-sample travel.
- A searchable fill element list is added to the left of the atomic-number box; typing a symbol or name fills Z.

### PALStudio
- The physical-variable window is the same shared dialog as DBStudio (nth-number spinner, sequence, and pattern extract).
- The first batch window shows the restored file list, can add files from more than one folder, and marks each file fitted, new, or missing.
- Already-fitted files are skipped unless Refit files that already have results is checked. With chaining on, the first new file starts from the last kept fit.
- Bug fixed: after fitting only the new files, choosing an old file in the main-window list showed the SIGMA curve and dropped the spectrum and the DeLTA fit.
- Bug fixed: A PALStudio batch window and a DBStudio batch window can both stay open. One no longer steals the click from the other.
- Some minor bug fixes

### DBStudio
- Reloading a project restores calibration mode, peaks, energies, channel ranges, the 511 keV lock, manual gain and offset, skip-headers, background windows, source correction, the energy-window lock, and the last fit. An 8,000-channel spectrum no longer comes back with the default search windows.
- The same batch-file list, incremental fit, taller first window, and shared assign-variables dialog as PALStudio.

### CDBStudio
- Auto-align / drift: 2D background is fitted once on the full matrix; slices only realign `Project(M)`. The same `B` is subtracted after recombination (no per-slice scaling of `B` by slice/full counts).
- 1D momentum spectra keep signed residuals: `Project(M) − Project(B)` with no clip-to-zero after recombination. Clipping negatives used to bias high-momentum ratio curves when a low-count spectrum was clipped more than a high-count one.
- Adaptive rebinning / smoothing on ratio curves is view-only; the archival pointwise ratio stays on the original 1D grid.
- Ratio export and display paths use the signed residual consistently (error bars stay non-negative magnitudes).

### Suite
- Plot Save as SVG/PDF: toolbar preloads matplotlib backends so Save works after 2D debug plots that use the Agg canvas.
- README screenshots for the hub and each Studio (already on the docs branch; tied to this release).
- README / changelog clarify that the public Windows build ships DeLTA and SIGMA only.

### Packaging
- Release zip is the frozen `PLS2026` folder only (`PLS2026.exe` + `_internal`). Source `.py` files are not included. CONTIN / POSFIT binaries are omitted from the public zip.

## v1.0.1 (2026-09-10)

Windows executable. The user manual is not included (still in draft). Help → User Manual looks for `docs/PLS_User_Manual.pdf` beside the program; that file will be added in a later release. The public build does not include the legacy Fortran CONTIN or POSFIT (PFPOSFIT) engines; PALStudio discrete and continuum analysis use DeLTA and SIGMA.

### DBStudio
- After batch, pick any file from the main-window dropdown and re-analyze it (same idea as PALStudio).
- Bug fixed. Analyze Current Spectrum always fits the spectrum shown in the main window.
- S/W windows are anchored on the measured 511 keV peak channel, not on the linear-fit prediction (511 − b)/g.
- 511 keV is locked on by default; unlocking requires a warning. Enabling a third/fourth calibration peak warns that S is only comparable if every spectrum uses the same peak set.
- Batch Excel: FWHM monitor energy is in the column header; cells are the measured channel of that peak (drift vs Status flags).

### VEPStudio
- Recovery-test log: pass = green, check = orange, fail = red (per trial, not the whole block).
- Bug fixed: Recovery initial guesses are clipped to TRF bounds.
- Bug fixed: Simulator clears previous exclude-from-fit points; hover no longer crashes after a length mismatch.

### Suite
- Help → User Manual opens the same `docs/PLS_User_Manual.pdf` in every Studio (manual to be added).
- Plot Save includes SVG/PDF backends.
- Opening an empty project clears the spectra, fits, and batch results still showing in open windows.

## v1.0.0 (2026-09-02)

First public Windows build on [GitHub Releases](https://github.com/fluidlight/pls/releases).
