# Changelog

## 1.6.0 (2026-11-24)

Charge flow, the analysis of Ivan Infante's group, with Bader charges computed from the density; charges from more
programs; plot pictures at the resolution you choose.

### Charge flow
- **Analysis › Charge flow**: the atoms' net charges explained as electrons moved along the bonds, the analysis of
  Llusar, El Adel et al., *ACS Energy Lett.* 2026, 11, 3945 ([doi:10.1021/acsenergylett.6c00422](https://doi.org/10.1021/acsenergylett.6c00422)),
  first written as [charge_flow](https://github.com/nlesc-nano/charge_flow) by Jordi Llusar (MIT). It works with any
  charges Kristyx reads (Bader, DDEC6, Hirshfeld, Mulliken, Löwdin, a column of a table) and draws:
  - arrows on the atoms, where their electrons go, colored by how much;
  - the dipole as one arrow, in Debye;
  - each selected atom's flow along each bond, also listed bond by bond.

  **Save tables…** writes the per-atom, per-bond and per-group numbers as CSV.
- Cordero radii × 1.2 decide the bonds by default, or the bonds the view draws; **Compare the two bond
  rules** says which bonds and arrows change. Atoms or pieces without bonds, and charges that do not add up to 0, are
  reported, never dropped silently.
- Solved as a sparse Laplacian system by conjugate gradients: a 2,119-atom quantum dot in 5 ms, where charge_flow needs
  seconds to a minute, with the same bonds and flows (to 10⁻¹³ e). Periodic cells work too.
- **Groups**: the electrons passed between groups of atoms, by element, by layer from the surface, or your own (the core,
  the shell and the ligands of a quantum dot, a selection each), with each group's charge.
- **From the surface inward**: the layers of charge_flow's "snowball" (depth = bonds from the surface, kept as the data
  `surface_depth`), the electrons each layer passes outward, and the arrows' sum from any layer inward as a yellow arrow.
- **Two states**: one charge set minus another (an excited state minus the ground state); **Keep a copy** keeps the first
  state's charges when the second state's file replaces them.
- **Compare every charge set**: the flows of every charge set loaded on the same bonds, with their dipoles and how alike
  their flows are.
- **2D map**: one layer of atoms with their arrows in the plane over the smoothed length of those arrows, as
  charge_flow's projected maps: planes (001), (010), (100), (111), (110) or facing the view, any
  layer, all atoms, the anions, the cations or a selection, and ten color schemes (soft inferno, inferno, magma,
  plasma, viridis, cividis, turbo, blue to red, gray, heat). It opens in the Plots panel: save it as PNG, SVG or CSV.
  `kristyx.charge_flow_map(...)` returns its numbers.
- **Every frame** of a trajectory: the arrows follow the time bar, and Plots over time shows the dipole, the arrows' sum
  and the group flows per frame. Bader runs on the frames load as **one ACF.dat per frame**, each placed on the frame
  whose positions it holds.
- Python: `kristyx.charge_flow(charges, bonds="cordero", minus=None, groups=None, layers=False, methods=False,
  frames=None, compare=False, save=None, ...)` returns the flows, vectors, dipoles, residuals, warnings, group flows,
  layers, the charge sets side by side and the series over frames; `kristyx.keep_charges(name)` and
  `kristyx.load_bader_frames(folder)`.

### Bader charges from the density
- **Analysis › Charge flow › Bader charges from the density**: Kristyx splits a CP2K density cube or a VASP `CHGCAR`
  into atoms itself, by the near-grid method with its edges refined, as the Henkelman group's bader program does; no
  `ACF.dat` is needed. On a 2,119-atom quantum dot (38.6 million grid points) it gives bader's electrons to 0.0006 e on
  every atom, in 20 s on 8 threads.
- GPW and GAPW: the net charges come from the pseudopotentials' valence electrons for a valence density, and from the
  atomic numbers for a density of every electron (GAPW with `TOTAL_DENSITY`), told apart from the total on the grid. The
  same holds for an `ACF.dat` of either.
- Under Advanced: the density, the basins from a reference density (bader's `-ref`), the on-grid method and a vacuum
  density. Python: `kristyx.bader(volume, reference, method, vacuum)`.

### Plots
- **Save picture** sits beside Save CSV. A small window first asks for PNG or SVG and the PNG's resolution (96, 150,
  300, 600 dpi or any from 50 to 1200), with the size it gives in pixels and centimetres; the resolution is written in
  the file, so documents place it at that size.
- The 2D map of the charge flow saves as the map alone, with its axes and color bar, at a size that fits it, not the
  whole panel around it.
- A 2D map with a very small scale (the difference of two close charge sets, say) numbers its color bar in a power of
  ten named in the bar's title, as 0 to 5.5 (10⁻⁶ e), instead of labelling every step 0.

### Charges from more programs
- Atomic charges from **Gaussian** (Mulliken and spins, Hirshfeld, CM5, NPA, Merz-Kollman and CHELPG ESP, APT),
  **ORCA** (Mulliken and Löwdin with spins, Hirshfeld, MBIS, CHELPG, NPA) and **Q-Chem** (Mulliken, Hirshfeld, CM5,
  ChElPG, Merz-Kollman ESP and RESP, NPA) outputs load with Edit › Add results. The final geometry's charges are
  kept, or one table per frame on the optimisation's trajectory.
- **Multiwfn** `.chg` files load as the charges their file name names (`water_cm5.chg`, `water_adch.chg`,
  `water_hi.chg` for Hirshfeld-I...). Their positions and elements are checked against the structure.
- **xTB** charges load from the `charges` file or from an xtb output.
- The valence electrons (ZVAL) of a VASP `OUTCAR` or `POTCAR` turn `ACF.dat` populations into Bader net charges. An
  `OUTCAR` without magnetic moments now loads, and one of another structure is refused.
- These files can also be dropped on the window or picked in File › Add.

### Docs and citations
- The README and the docs show the charge flow and the Bader charges on the InAs@CdSe quantum dot of the paper:
  renders, the Charge flow page, and its 2D maps in the light and dark themes (`tools/docs_charge_flow.py`,
  `tools/docs_charge_flow_shots.txt`).
- The charge-flow guide says how the paper's Figures S5, S6 and S10 were made again from its twelve models, and lists
  its references.
- **How to cite** (README, docs, `CITATION.cff`) names the group's work Kristyx carries: the charge-flow paper (Llusar,
  El Adel et al., *ACS Energy Lett.* 2026), charge_flow and QD Builder, with the Bader and covalent-radii papers of
  the methods Kristyx follows.

## 1.5.2 (2026-11-23)

A new name, **Kristyx**, with a new logo, the Apache License 2.0, and a version for Linux: Windows, macOS and Linux
from one code base.

### A new name: Kristyx
- The program is now called **Kristyx**: the window, the installers, the `kristyx` command, the
  Python module and the docs. Scripts written for earlier versions need `kristyx.` in front of their calls
  (`kristyx.bond_length(1, 2)`).
- Sessions are saved as `.kristyx`. Sessions of earlier versions (`.morion`) still open: double-click, File › Open or
  `kristyx.load()`.
- At its first start, Kristyx takes over the settings, the user folder (`startup.py`, site-packages) and the MACE
  installation of the earlier version, so nothing has to be downloaded again. The Windows installer replaces the
  earlier version.
- A new logo: a sapphire K.
- The source moved with the name: [github.com/nlesc-nano/Kristyx](https://github.com/nlesc-nano/Kristyx) (the old
  address forwards there).

### License and citation
- Kristyx is licensed under the **Apache License 2.0** (was MIT): anyone may still use, change, share and sell it, now
  with an explicit patent grant, the program's name and logo kept out of the license, and the attribution in `NOTICE`
  carried along by every version made from it. Releases up to 1.5.1 stay under the MIT License.
- `NOTICE` (installed as `NOTICE.txt` on Windows, macOS and Linux) and `CITATION.cff` name the author, Abdessamad El
  Adel (BCMaterials); GitHub's **Cite this repository** gives the citation. Help › About says the same.

### Linux
- **An AppImage for 64-bit Linux** (glibc 2.35 or later: Ubuntu 22.04 and later, Debian 12, Fedora 36 and later,
  RHEL 9...), with Qt, Python 3.13, OSPRay and QD Builder inside. `kristyx FILE` in a terminal opens the window and gives
  the prompt back at once (closing the terminal leaves the window open; its messages go to
  `~/.local/state/Kristyx/kristyx.log`); the command-line modes stay in the terminal (`--info`, `--select`, `--export`
  and `--python` also without a display; renders, movies and scripts need one, or `xvfb-run`). Help › Command line
  installs the `kristyx` command in `~/.local/bin` and adds Kristyx to the applications menu with its file types. The
  theme "Same as the desktop" follows the desktop's light or dark style through its portal. Built by
  `tools/linux/build_appimage.sh` (or `tools\linux\build_in_wsl.ps1` from Windows, in WSL's Ubuntu 22.04). Not yet on
  Linux: OptiX and VisRTX.
- **Linux in WSL (Windows):** the window opens on the Windows desktop (WSLg), and OpenGL runs on the graphics card
  through Mesa's D3D12 driver instead of the processor (tested first in a separate process; the NVIDIA card on laptops
  that also have the processor's graphics; `KRISTYX_WSL_GPU=0` keeps the processor). The install guide has the steps.

### Fixed
- **macOS:** View › Theme says *Same as macOS* (it said Windows).
- Built-in shell crystals of the Build tab saved by earlier versions are read again.

## 1.5.1 (2026-11-13)

The fixes for the 148 problems the 1.5.0 bug hunt found (command line, Python, the window with real mouse and keyboard,
and the group's own CP2K and GROMACS files), the simpler ways it suggested, and a dark theme: a hot-fix release of
1.5.0, tried out as the test build 1.5.1.dev1.

### New
- **Light and dark theme:** the sun/moon button at the right of the ribbon's tabs switches the whole window at once;
  View › Panels › Theme: Light, Dark or Same as Windows (the default, which follows Windows' app mode). Plots, icons,
  the periodic table, tips and the title bar follow; atom colors, color maps and the 3D view's background do not. Python
  `theme()`, terminal `theme`.
- **Adding a trajectory:** File › Add trajectory / volume / results…; a hint on the time bar of a one-frame structure;
  an `md.xtc` opened alone finds its `md.gro`; Recent files remembers "md.gro + md.xtc" and opens both; the frame tips
  say which file each frame comes from (as GROMACS counts them).
- **Slicing planes:** Analysis › Slice › Add plane; a new plane takes the next free axis; Add and Remove outside
  Advanced; "N of M atoms kept" on the page and in the status bar.
- **Comparing structures:** an overlay whose atoms match by index and differ by a rigid move is fitted at once (window
  only), with a Best fit switch beside the RMSD; **Show what moved** fades the structure, colors the atoms that moved by
  distance, draws their arrows and lists the most displaced.
- **Forces:** a CP2K `*_frc_md.xyz` dropped on its positions loads as force arrows in Ha/Bohr; arrows start at the atom's
  surface, Auto sizes them from the typical force, **Arrows only** hides the rest; the Unit row can declare a unit.
- **Plots:** a unit list and "relative to frame 1" for energies, a/b/c and Save CSV on the planar average, Save
  picture (PNG/SVG) and Copy picture, file names after the plot and the structure, time as the x axis when frames have
  one; RMSD and RMSF over a frame range (`frames=`), and Cancel keeps what was computed (RMSD, RMSF, RDF).
- **Export and sessions:** the Export form starts on the frame on show for another structure, asks before a very large
  export, and says before Export what the format will change; Save session saves every open tab (or only this one);
  `--export ... --trajectory FILE`.
- **Selecting and measuring:** an expression box with a live count on the Select page; a new measure mode starts fresh
  after a finished measurement; the atoms of an undone delete come back selected.
- **Building and solvating:** Add shell in the Layers card; a typed size stays when the material changes; tab names say
  the centre and the ligands; plain build progress; "cancelled" lines; the reason Pack is greyed.
- **The window:** a frame on the view shows what a render will hold; tab names keep 12 letters and **List all tabs**; a
  dock button on every panel and View › Panels › Dock all panels; a sample gallery; the terminal stays folded on first
  start; a terminal line can be stopped (**Stop**, Ctrl+C, Esc) while the window keeps painting.

### Fixed
- **Wrong data, silently:** extended XYZ forces reopened 51 times too small; LAMMPS data lost every element when one type
  had none; GRO gave each frame of a cell-less trajectory its own box; plain XYZ repeated the first frame's energy;
  sessions brought forces back in the wrong unit; undo after `set_positions` tore the structure; decimal commas and `****`
  were read as numbers; Bader volumes were Bohr³ labelled Å³; a CP2K log on a trajectory loaded as junk columns; the same
  `.xtc` could be added twice.
- **Crashes and freezes:** very large repeat counts, distances, bond lengths, particle sizes and nested recipes; text
  that is not UTF-8; about 1,240 progress windows from one Python loop; a sign-out during a job; the CUDA MACE helper's
  exit crash; a long terminal line that could not be stopped.
- **Memory and speed:** a 485 MB cube takes about 1 GB instead of 4.6 GB, and levels down to 0.01 draw; RMSD with colors
  on a 50,000-frame trajectory is refused before it asks for 33 GB; combined volumes no longer pile up; many atoms on
  one spot, many recipe keys and many representations no longer slow Kristyx down quadratically.
- **The window:** cards no longer run wider than the side panel, and the panel gets its width back; folds without jumps;
  round radio buttons; a visible keyboard focus ring; legends, status bar and section lines that stay current; Play at
  the last frame starts again.
- **Command line:** `--python` in a console (output, prompt, Ctrl+C); Ctrl+C on `--movie` leaves no broken file; errors
  on standard error; cube files in `--info`/`--select`/`--export`; a stopped `kristyx` ends Kristyx.exe too.
- **Python and the terminal:** values out of range raise ValueError naming the range, NaN and infinity are refused, wrong
  indexes raise IndexError, `sys.stdout.reconfigure()` works, and commands refuse words they do not take.
- **Solvating and building:** water no longer fills coarse-grained solvent; core/shell builds offer only the particles;
  impossible recipe values and ligand names are refused before QD Builder runs; QD Builder's work folders are removed.

### Changed
- Switching periodic boundaries is an undo step of its own.
- A repeated trajectory is skipped with a message (Edit › Add trajectory still adds it again).
- Water boxes around a structure no longer fill its closed cavities.
- LAMMPS data of a mixed system writes an Atom Type Labels section (LAMMPS 2022 or later).
- `--overlay-frame` and `--overlay-set` errors exit with code 1.

## 1.5.0 (2026-11-11)

The work after 1.2.0, tried out as the test builds 1.2.1.dev0 to 1.2.1.dev26.

### New
- **Feel the forces** (the Live energy card's switch, next to Relax the rest while moving, off by default): while
  selected atoms are dragged in Move atoms, MACE pulls them back as on a rubber band from the pointer, harder the farther
  they are from where the structure wants them. A loose atom follows the pointer, a bound one barely moves, and a bond
  that breaks lets it catch up; let go, and they stay where they are drawn (one Undo step; the status line says how far
  they were pulled back). Advanced › Pull back: Gentle, Firm (the default) or Strong. On a Mac's Force Touch trackpad a
  tap is felt each time the energy rises by a step (Advanced › A tap every: 0.02, 0.05, 0.1 or 0.2 eV), a firmer one
  every tenth, a click into place below the start; going back down is silent. Rotate atoms only taps; with Relax the rest
  while moving the pull comes from the relaxed structure. Python: `feel_forces(on, pull, step)`, `feel_drag(atoms, moves)`.
- **Relax the rest while moving** (the Live energy card's switch, off by default): while selected atoms are dragged in
  Move atoms or Rotate atoms they follow the pointer, and MACE relaxes the other atoms at the same time; after the drop
  they go on until the forces settle (Optimize's threshold, 300 steps at most). The badge shows the relaxed ΔE, the drag
  and its relaxation are one Undo step, the settled structure joins the Minima ("relaxed while moving"), and dragging
  again before it settled goes on from where it got. By default only the atoms within 8 Å of the dragged ones relax, the
  far ones fixed (Advanced › Relaxing › Every atom for all). On an RTX 3060 laptop GPU, a surface Cd pulled 1 Å: 381
  atoms 13 steps/s, settled 1.7 s after the drop; 2,509 atoms 15 steps/s, 1.5 s. On the CPU it says a step takes seconds
  and relaxes the near atoms only. Python: `live_energy(relax=True, every=False)`, `relax_drag(atoms, moves)`.
- **The energy reference** (Energy page): ΔE counts from one chosen reference on the live energy badge, its plot, the
  Plots panel and the Minima, with the first one in their tips. When Optimize ends, whichever atoms it moved (every atom,
  only the selected atoms or all but them), a small window asks whether the optimized energy becomes the new reference:
  **Use the new energy** or **Keep the old reference**, with *Remember my choice* (it says so when the run stopped before
  converging; Optimize › Advanced › New reference asks again). The Live energy card gets **Set the reference here** and
  **Back to the first reference**. Scripts are never asked. Python: `energy_reference()`,
  `set_energy_reference(energy | 'here' | None)`, `optimize(reference=True)`.
- **Optimize after a build:** when a build ends, a window asks *Optimize the new structure with MACE?*, with each
  particle's atoms and about how long it takes on this computer. **Optimize** optimizes every atom beside the window (the
  particles of one build one after the other), each taking its optimized energy as its reference; **Not now** leaves them
  as built. Without MACE it offers the install first. *Remember my choice*; Build › Advanced › After a build asks again.
  Once accepted (or answered by a remembered choice), the window goes to the **Calculate** tab and the side panel to the
  Energy page at Optimize, where the run's progress and outcome are, instead of staying on Build.
- **Energies with MACE** (Analysis › Energy, Calculate › MACE, the Energy page; guide: Energies with MACE): the machine-learning
  potential MACE, run in a Python environment that has torch and mace-torch (found automatically, or chosen; on the GPU when
  torch has CUDA). Foundation models MACE-MPA-0 (the default), MACE-MP-0, MACE-OMAT-0 and MACE-OFF23, or a model file.
    - **Live energy:** while atoms move or turn, a label beside them shows how far the energy is above the lowest seen, green at
      the lowest, then yellow, red and purple, with an arrow downhill; **Back to the best**. MACE stays loaded; about 0.13 s per
      energy for a 381-atom dot on a laptop GPU.
    - **Energy maps:** the selected atoms, held rigid, moved over a box or sphere around their place (and turned, for groups);
      the map opens as a volume with a surface around the low region, a **2D map** window (the lowest energy along each line,
      or a slice; save as PNG or CSV) and **Move to the lowest**.
    - **Optimize structure:** FIRE, BFGS or LBFGS down to a force threshold, with every atom, only the selected ones or all but
      them moving; the path opens in a new tab with its energy in the plots.
    - **Energy and forces:** forces as arrows (`mace_force`) and per-atom energies as data (`mace_energy`).
    - **Energy and forces plots** (Plots panel, the first plot while atoms are moved): every energy of the live energy is a
      point, the energy on the left (dots in the label's colors) and the forces as arrows on the right, against the same x:
      the move, the path travelled, the distance from the start, or a position (x, y, z; a, b, c in a cell). Three arrows,
      each shown or hidden by its chip: the push on the selected atoms, the largest force on any atom, and the way to the
      lowest (from the energy map, or estimated with one more energy along the push). The arrows lie in the plane of the
      screen and follow the view. A click puts the atoms back at that move (Undo goes back), a drag runs through the moves.
      Optimization paths keep each step's forces and show the same plots per frame. Copy table and Save CSV.
    - **Energy maps in 3D:** the map window shows the map flat or as a surface whose height is the energy, with contours on
      the floor, a box with grid lines, a color bar (energy colors, viridis or red to yellow) and the moves as dots; drag
      to turn it. A click on the map (flat or 3D) moves the atoms there. **Show in 3D** (Plots) opens it, computing a quick
      map of the **plane of the view** (a new region) when there is none.
    - **The moves in the view:** dots where the moved atoms went, colored by energy, with their arrows in 3D (the atoms fade);
      a click on a dot goes back to that move. **An arrow on each selected atom** shows each one's own force.
    - **MACE without conda:** the first MACE tool used (or **Install MACE** on the Energy page) installs it once in
      Kristyx's own folder with uv: its own Python, PyTorch for the computer's NVIDIA GPU, Apple GPU or CPU (uv matches
      the driver), and mace-torch; a progress bar and Cancel; **Update MACE** and **Remove MACE** under Advanced.
      Python: `install_mace()`, `remove_mace()`.
    - **Everything MACE in one place:** the **Energy (MACE)** group of the Calculate tab (Live energy, Optimize, Energy
      map, Energy and forces, Back to the best, Move to the lowest); the Analysis and Edit tabs no longer carry copies.
    - **The Energy page** says what MACE, the energy map and Optimize do; the quick map (the plane of the view) is the
      default; **Detail** (coarse, normal, fine) replaces the spacing; Python, device and optimizer wait under
      **Advanced**; the map's volume options stay on the Volumes page.
    - **The live energy badge** sits in the top-right corner of the view, never over the structure.
    - **Optimize shows the path as it goes:** the new tab opens at the start and grows step by step, with the energy in
      Plots; Cancel keeps the path so far.
    - **The Energy and forces plot follows the moves:** the latest 30 (a double-click shows all); a far-off energy or
      force no longer squashes the others (they sit on the top edge).
    - **The Apple GPU on the Mac:** MACE runs on Apple Silicon GPUs (Metal) when the device is Automatic or Apple GPU:
      the model is loaded on the CPU in single precision and moved over, and MACE before 0.3.17 keeps its sum of the
      atoms' energies in single precision there (the Apple GPU has no double precision). If the GPU does not work with
      the installed torch and MACE, it falls back to the CPU and says why.
    - **The MACE models from GitHub:** the Model list holds the recommended foundation models of
      github.com/ACEsuit/mace-foundations, grouped by use: MACE-MPA-0 (the default), MACE-OMAT-0 (and small),
      MACE-MATPES-PBE-0 and MACE-MATPES-r2SCAN-0, MACE-MP-0b3, MACE-MP-0 (small, medium, large), MACE-MH-1 (crystals,
      surfaces and molecules in one model), MACE-OMOL-0 (and its 4M version), and MACE-OFF23. Each downloads once from
      GitHub when first chosen or used, with a progress bar and Cancel, into Kristyx's own folder (a copy MACE downloaded
      before is used where it is); a model under the Academic Software License asks first. A tip on each says what it
      suits, its size and its licence. **Head** picks MACE-MH-1's output (the DFT to match); **Charge** and **Spin
      multiplicity** appear for MACE-OMOL-0. Models whose energies count from free atoms (MACE-OMOL-0, MACE-OFF23,
      MACE-MH-1's molecular heads) run in double precision: in single precision a nanocrystal's energy rounds to 0.5 eV
      (on the Mac, Automatic runs them on the CPU). **Remove models** under Advanced. Python: `mace_models()`,
      `download_mace_model()`, `remove_mace_models()`, and `mace(head=..., charge=..., multiplicity=...)`.
    - **MACE fast on the Apple GPU:** Kristyx's copy of mace-mps-kernels (fused Metal programs for MACE's convolutions
      and symmetric contractions; MIT, by Yike Ye) comes with Kristyx and is put in when a model loads on the Apple GPU,
      after a check against MACE on a test cluster. On an M1: 43 ms per energy and forces for a 149-atom CdSe dot, 0.56 s
      for 2,509 atoms, 5 to 8 times the M1's CPU and faster than an RTX 3060 Laptop GPU; without them the Apple GPU was
      slower than the CPU, so Automatic takes the CPU when they cannot be used. Kristyx's changes to the kernels: layers
      wider than 256 channels (MACE-OMOL-0), the probe in the model's own precision, element-agnostic products
      (MACE-MH-1 and OMOL-0), and a plain-PyTorch reference of both operations; `tools/check_mace_kernels.py` checks
      their tables against MACE anywhere (MPA-0, MP-0, MH-1, OMOL-0 and OFF23 agree to rounding).
    - **MACE 0.3 pinned:** Install MACE and Update MACE take mace-torch from 0.3.17 up to 0.4 (the rewrite, with another
      model format, comes when Kristyx is ready for it).
    - Python: `mace()`, `energy()`, `energy_map()` (`region='plane'`), `move_to_lowest()`, `optimize()`, `live_energy()`,
      `energy_moves()`, `energy_point()`, `energy_plots()`, `forget_moves()`.
- **Volumes:** a **Low region** lobe (the surface around the values below the isovalue), a **Projection** (the lowest value along
  a grid axis, on the box's far face) and the **Energy** color map (green, yellow, red, purple).
- **Every renderer on Windows and macOS:**
    - **OSPRay on the Mac** (Apple Silicon and Intel Macs): Intel's macOS libraries for both processors in the app; Intel Macs need AVX2 (every Mac that runs macOS 12 has it; Rosetta before macOS 15 does not, and Kristyx then says so).
    - **OSPRay's Mode:** the path tracer (light bounces between atoms; its light matched to the ray tracer's brightness and colours) or the faster ray tracer, on both systems. The panel's Ambient occlusion and Shadows are for the ray tracer. `--ray-tracing`; Python `render(..., path_tracing=False)`.
    - **Metal RT,** the OptiX ray tracer on Apple GPUs (Apple Silicon, and Intel Macs whose GPU supports Metal ray tracing): the same materials, soft shadows, ambient occlusion, glass and depth cueing, with Open Image Denoise. `--engine metal`.
    - **POV-Ray on the Mac** is found where Homebrew puts it, also when Kristyx is opened from the Finder.
- **QD Builder in the Build tab:** the group's nanocrystal builder (nc-builder, Ivan Infante, with its C++ kernels of the native-v0.1.0 release) now does the building (Windows and Apple Silicon Macs), shipped with Kristyx with the Python packages it needs (pymatgen, RDKit, ASE, ...) and run by Kristyx's own Python as a separate program, with live progress and Cancel. It replaces Kristyx's C++ port, so there is one builder; on Intel Macs, which those packages no longer support, the Build tab is greyed out and everything else works. New in the panel, each with tips on every field:
    - **Post-treatments:** polar {111} reconstruction, alloying, Z-type displacement, neutral exchange, X-type ligands (real molecules from SMILES: carboxylates, thiolates, ammonium), Z-type ligands (CdCl₂, ...; per facet family), a Z-type target, and L-type ligands (amines, phosphines), each with its passes; the terminal and the manifest say what each did.
    - **Core/shell and core/crown particles** from built-in crystals or CIF files, with a mixed interface and the core fitted to its own lattice; **twin planes**; **facet distances** and **target mode** (the best cut for a size and facet areas); facet areas, edges and site roles and the composition `[CdSe]_m(CdCl₂)_k` in the manifest.
    - **Post-treat the structure on show** (an existing particle) and **Find post-treatment options** (what the treatments can act on, with counts, shown under each treatment and used for new passes).
    - **Tools:** QD Builder's facet analysis with recipe hints, a size series, core/shell interface candidates (with lattice matching), Janus particles from a Janus recipe, and library series.
    - Recipes open and save with all of this (stacks with their CIF files; built-in crystals as `kristyx:<material>`). Python: `build_nanocrystal()` (with `formula` and `manifest`), `post_treat()`, `nanocrystal_options()`, `nanocrystal_tool()`, `qd_builder()`.
- **Time left in the render window:** a render and a movie say how long they still take, steadied so the figure reads calmly.
- **Cancel a render:** Render image shows a progress window with **Cancel** for every engine but OpenGL, and Cancel now stops a movie at once, also in the middle of a frame.
- **Kristyx --python:** Kristyx's own Python run as a program (`Kristyx --python -c "..."`, a script, or `-m module`), as QD Builder is run.
- **A tip on every tool:** rest the mouse on any ribbon button or side panel button or setting for a short note on what it does (one table of tips for the panel, `qt/panel_tips.cpp`).
- **Greyed-out tools say why:** resting the mouse on a greyed-out button or setting of the side panel now shows the reason in orange, as the ribbon already did: "Select atoms first", "Needs a periodic cell", "Choose a coloring with a range", ...
- **GROMACS XTC and TRR trajectories:** open or drop them on their structure (`.gro`, `.pdb`), or **Edit › Add trajectory**. They are read frame by frame from disk, so long runs open at once. XTC with GROMACS' compression, TRR in single or double precision; the box of each frame comes along.
- **Back to the start:** a button beside Reset view (and in the History groups) undoes every edit at once and fits the view; Redo brings the edits back one by one. Python: `undo_all()`.
- **Solvate › Space around:** an empty distance added on every side of the region in the packed system's cell; the molecules stay inside the region. Python: `solvate(..., margin=5)`.
- **Spheres + dynamic bonds:** a style with every atom as a sphere and the bonds found again in every frame (Display › Style › Spheres + bonds). Its **Atom size** slider sets the spheres (a share of the van der Waals radius), **Bond size** the bonds. Python: `add_rep(style='spheresdynamic', atom_size=0.3)`.
- **Bonds up to** is a slider in both dynamic styles: far left uses the bond rules, otherwise a length up to 6 Å.
- **The view's own buttons:** Undo, Redo and Reset view at the upper left of the 3D view.
- **The atom line:** along the bottom of the view, the selected atom's index, element, type, residue, position, coordination number and per-atom data; for several atoms, their count and centre.
- **Solvate › Custom box,** first among the presets and the panel's starting point: an empty periodic box of the side lengths you type, where each molecule has its own amount (no mixture density): a liquid at its own density, a gas at its own pressure and temperature (the new **T (K)** column), ions in mol/L, molecules from files as a number. Python: `solvate(..., preset='custom box', size=40)`.
- **Solvate › mg/mL:** a mass concentration beside mol/L. Python: `'5 mg/mL'` or `(5, 'g/L')`.
- **Solvate › a gas by its pressure:** the **bar (gas)** unit packs a molecule as an ideal gas at that (partial) pressure and its own temperature. Python: `'0.2 bar'` (also atm, kPa) at `temperature=`.
- **More trajectory formats:** AMBER NetCDF (`.nc`, `.ncdf`, `.ncrst`) and AMBER text (`.mdcrd`), which hold positions only and go onto the structure on show like XTC; ASE trajectories (`.traj`) with their energies and forces; animated XSF (`.axsf`, XCrySDen and Quantum ESPRESSO) with forces; Tinker ARC with its bonds; DL_POLY HISTORY. NetCDF and ASE files are read frame by frame from disk. Each reader is tested against what mdtraj or ASE read from the same files.
- **Undo takes back slicing:** Slice the view, Slice through atoms, Map on planes and each change in the Slicing planes panel are Undo steps (a slider drag is one), and **Back to the start** undoes them too. So do `kristyx.slice()`, `slice_planes('any')` and `remove_slice()`.
- **Polyhedra from a chosen pair:** with the Polyhedra style, **Corners** picks the element of the corners and **Corners up to** their distance from the centre (far left: the bond rule of the pair), across the periodic cell too, without changing the bonds; the default, **Bonded atoms**, is as before. Python: `add_rep('element Pb', style='polyhedra', corners='Br', corner_cutoff=3.6)`.
- **Co-solvents and ligands of syntheses in Solvate:** oleic acid, oleylamine, stearic, myristic and lauric acid, hexadecylamine, octylamine, 1-dodecanethiol, trioctylphosphine and its oxide, each with liquid-like shapes and a liquid density; names or abbreviations work in Python (`'OA'`, `'OAm'`, `'TOPO'`).
- **Solvate › amounts in mL:** parts by volume, as recipes give them (10 mL ODE, 1 mL oleic acid): the liquids fill the region together, each at its own density. Python: `'10 mL'`. The **Hot injection** preset sets up ODE, oleic acid and oleylamine 10 : 1 : 1 by volume around the structure.
- **Solvate › Add file…** as a button: xyz, gro, cif, pdb, mol2 and the other formats Kristyx reads. A file holding many copies of one molecule (a .gro solvent box, a crystal's cell) gives one copy, made whole across the cell faces first.
- **Minima with MACE** (Calculate tab, Energy page › Minima):
    - **Roll downhill** (hold ++g++): the selected atoms (every atom without a selection) step along their forces, 0.12 Å per
      eV/Å and at most 0.2 Å, each step on the forces of where they are; held, they slide into the nearest minimum while the
      arrows shrink. A roll is one Undo step.
    - **Find other minima:** the selected atoms are pushed at random (0.5 to 1.5 Å away, a group turned too) and each try
      is relaxed while the other atoms stay; the different minima found join the list (20 tries by default, under Advanced).
    - **The Minima list:** every minimum reached for the structure on show, the lowest first, with its energy from where
      the list began (ΔE, negative when lower), how it was found (search, rolled downhill, came to rest, optimize, energy
      map) and how far the atoms moved to get there; a click on a row puts every atom there, **Go to the lowest** takes
      the lowest known (the list, the live moves, the map).
    - Python: `roll_downhill(steps)`, `find_minima(tries)`, `minima()`, `go_to_minimum(i)`, `go_to_lowest()`,
      `clear_minima()`.
- **MACE faster on NVIDIA GPUs:** Kristyx's kernels, translated from Metal to CUDA, are compiled on the computer by the
  CUDA compiler library inside PyTorch (nothing to install) and kept on disk, and checked against MACE when a model
  loads; MACE runs without them when the check fails, `KRISTYX_CUDA_KERNELS=0` turns them off. On an RTX 3060 Laptop GPU,
  MACE-MPA-0, energy and forces of CdSe dots: 381, 771, 1,143, 1,901 and 2,509 atoms in 76, 89, 114, 156 and 225 ms
  instead of 117, 219, 321, 536 and 1,700 ms (energies within 1 meV). Float32 models; the first load compiles them
  (about 14 s, once). The Energy page says *Running on the GPU (NVIDIA GeForce RTX 3060 Laptop GPU, CUDA kernels on 4
  of 4 blocks)*.
- **Live energy of large structures on the region a move reaches:** from 1,500 atoms (not periodic), a move recomputes
  only the atoms within MACE's reach of the moved ones (12 Å for MACE-MPA-0), on a cluster twice as wide: the same
  energy and forces on the moved atoms as a full energy, 96 ms instead of 180 ms for a surface atom of a 2,509-atom dot.
- **The moves' energy under the live badge:** a small plot of the energy from the start (ΔE) of the latest 30 moves, as
  the Plots panel draws it (dots in the badge's colors, the start and the lowest as lines, the move on show ringed), with
  what the last move did in its heading (green downhill, red uphill). A click on a dot puts the atoms back at that move.
- **Coarse-grained solvents (Martini 3)** in Solvate: water (one W bead for four molecules), hexane, octane, hexadecane,
  chloroform, methanol, ethanol, 1-octanol, DMF, DMSO, acetonitrile, benzene and toluene, with the bead types, names and
  residues of the Martini 3 topologies (Souza et al. 2021; Alessandri et al. 2022) and their bond lengths, angles and ring
  constraints. Beads are drawn at their size (regular, small, tiny) and colored by their chemistry, are packed at the
  tolerance set (the Packing card suggests about 4 Å for beads), and a liquid gets its real number of molecules. MACE
  refuses beads with a clear message, and live energy says it computes real atoms only. Python:
  `solvate({'cg_water': '0.997 g/cm3'})`.
- **Co-solvents apart from the solvents:** Solvate's Add menu has **Solvents** and **Co-solvents** (acids, amines, TOP,
  TOPO, thiols); the table shows each row's role; Select and Remove take everything packed, the solvent (with gases and
  ions) or the co-solvents. Python: `select_solvent(part='cosolvents')`, `remove_solvent(part='solvent')`.
- **Back to the tab before:** a ← button beside File (and ++alt+left++) returns to the structure tab you had open before
  (CdSe nanocrystal, then the solvated system...), one step at a time. The active structure tab is filled with the accent
  color, as the ribbon's active tab.
- **Long jobs beside the window:** Solvate's packing, QD Builder (build, post-treatments, Find options, facet scans,
  interface scan, Janus particles, size and library series) and the MACE jobs (energy map, Optimize, Find other minima,
  Energy and forces) run while the window stays free: other tabs, the view, other pages. Each shows as a row in a strip
  under the view (its bar, stage, time and Cancel); rows stack when several run. Results go where they belong: a new tab
  for a packed system, a particle or a path; the tab a map or a minima search started from (if its atoms changed
  meanwhile, a line in the terminal says the result was not applied). A running job's button is greyed with a tip saying
  so; closing its tab or the window stops it. Live energy waits while a MACE job runs, and its badge says so. Scripts and
  Python stay as they were (they wait). Renders, export, trajectory reading and Install MACE still show their own
  progress window.
- **Recolor from the atom counts:** a click on an element in the box at the lower right of the view picks its color
  (Edit › Undo goes back).

### Changed
- **Closing asks before losing work:** closing a tab (its ×, a middle click, Ctrl+W, Close the other tabs) or the window
  with changes not saved asks first: **Save session...**, **Close without saving** or **Cancel**, with *Do not ask again*
  (File › Ask before closing turns it back on). A changed tab carries a ● on its tab and in the window title.
- **The keyboard goes back to the 3D view** after a click on a ribbon button or tick, the time bar, or a side-panel button
  or tick, so single-key shortcuts (Space, the arrow keys, P, C, F, ...) work at once; side-panel sliders, lists, tables
  and number boxes keep it for their own keys.
- **The time slider goes to the frame clicked** (a click beside the handle moved 10 frames toward it), and a drag may
  start anywhere on the slider.
- **A faster start:** the window shows its first picture in about 1.2 s instead of 2.3 s; side panel pages are made when
  first shown, the settings are read once, and Python starts once the window is up.
- **QD Builder ships compiled:** the first build after installing, or after the temp folder is emptied, takes about 3 s
  instead of 7 s (the default CdSe dot); the installer is about 17 MB larger.
- **Edits on large structures are much faster in the window:** a one-atom move takes 5 ms instead of 0.32 s on 10,648
  atoms, 41 ms instead of 0.66 s on 97,336 and 0.37 s instead of 2.9 s on a million; a delete 19 ms and an undo 9 ms
  instead of about 0.28 s on 10,648. The lattice and surface checks behind greyed tools run in the background.
- **A selection click only updates the highlight:** 1.6 ms instead of 25 ms on 97,336 atoms, 11 ms instead of 0.26 s on
  a million. A change of style takes 25 ms instead of 0.12 s on 97,336 atoms, 0.25 s instead of 1.45 s on a million.
- **Undo keeps only what an edit changed:** a move, a turn or a drag keeps the old positions of the atoms it moved, so
  moving one atom of a million-atom structure adds about 0.1 MB instead of 110 MB. The history keeps the last 100 steps
  within about 1 GB of memory (fewer steps for large structures); at a million atoms it could reach 13 GB.
- **Selection language:** `atom X` is the atom name (as `name X`), the type only for atoms without a name (a script
  that used `atom Si` for a type needs `type Si`); `type 1 to 2` and `type 1-2` take every numeric label in the range;
  all comparisons share one tolerance, so `x >= 19.74` agrees with `x == 19.74`; nesting over 100 levels is an error.
- **Values out of range raise instead of being replaced:** `render()`, `movie()` and the terminal's `render` and `movie`
  take 16 to 16384 px and 1 to 100000 samples (`width=None`, not 0, keeps the Render section's size), `fps()` 1 to 240,
  `rdf()` and `pmf()` (and the Analysis dialog) up to 100000 bins, `planar_average(window=)` up to the grid's length.
- **Command line limits:** `--size` takes 16 to 16384 px a side, `--frames 5:1` is an error (it was read as 1:5),
  `--fit-cell` needs a padding above 0, and `--replicate` beyond 20 million atoms or the free memory is refused.
- **`--script` returns the script's exit code:** `sys.exit(3)` gives 3 (it gave 0), `sys.exit('text')` prints the text
  and gives 1; an exception still gives 6.
- **PDB and GRO export refuse values that do not fit their columns:** a coordinate outside -999.999 to 9999.999 Å (GRO:
  -9999.99 to 99999.99 Å) or a cell edge of 100000 Å or more stops the export, naming the atom, and no file is written.
  PDB atom numbers above 99999 and residue numbers above 9999 give a warning.
- **LAMMPS dump and data exports turn vectors with the cell:** forces, velocities and the other vectors turn with the
  positions when the cell is turned into the LAMMPS orientation.
- **Bonds are written:** PDB export writes CONECT records, and LAMMPS data a Bonds section, for a structure whose file
  gave bonds (or with molecules packed by Solvate), so it reads back with the same bonds.
- **`center()` returns the centre** it moved the view to, as (x, y, z) (it returned None).
- **Render: a snapshot, an image or a movie, one at a time.** A switch over the Render panel's main button picks
  **Snapshot** (the view as it is on screen at its size, double or triple, optionally transparent: *Save snapshot...*),
  **Image** (rendered by the renderer above: *Render image...*) or **Movie** (*Render movie...*); only that one's section
  shows, and the Renderer section hides for a snapshot. The Movie section holds what the movie window asked: format (MP4,
  GIF, PNG frames), size, frames from, to and every, frame rate, spin, turntable frames, and under Advanced the spin axis
  and the point it turns about; a structure of one frame turns once by default. Render › Movie (Ctrl+M) opens the panel
  at Movie.
- **Optimize after a build of several particles:** the window lists each particle (its atoms and about how long it takes)
  with a tick, all ticked at first; Optimize optimizes only the ticked ones, one after the other, and is greyed while
  none is ticked.
- **Display › Look shows the material:** a Material row (Standard, Matte, Glossy, Metallic, Glass, Cartoon), the same
  setting as the Display tab's Material, and the section's line names it ("Size 1.00, matte, no labels").
- **Rotate atoms takes two atoms or more:** one atom turned about its own centre stays where it is. With fewer than two
  selected, Edit › Rotate atoms is greyed with the reason in its tip, a tap of R says so in the status bar instead of
  starting a mode that does nothing, and a drag with R held turns nothing. When the selection drops to one atom in the
  rotate mode, the mode stays (R or the button leaves it) and a drag says why. Move atoms still moves a single atom.
- **Add atom** (Edit tab and the Edit panel): one button that opens the periodic table; then each click in the view adds
  an atom of that element, bonded to an atom clicked (on the side clicked) or in the plane through the centre of the view,
  until Esc or the button again. The card shows the element being added (click it for another one) and the status bar
  says it; Ctrl+click still selects. The coordinates table and the typed element box are gone; Python's `add_atoms()`
  keeps exact positions for scripts.
- **Tables of the side panel:** a cell you type in (γ and hkl of the facets, a charge, a ratio, a count, a SMILES...) is
  drawn as a small input box, its border darker under the pointer; choices keep their arrow and read-only cells stay
  plain text, so the look says which cells change.
- **Build:** *Centre › These species* is a tick chip per species of the crystal instead of a typed list (at least one
  stays ticked, the chips follow the crystal). In Post-treatments the element cells are picked, not typed: Replace,
  Cation, Anion, On and Element list the structure's species and the placeholder ligand, and With opens the periodic
  table. Passivation shows *When Q > 0* first, always; the rest stays under Advanced.
- **Clicking selects, the view stays:** a double-click on an atom selects it as a click does (two quick clicks used to
  centre the view on the atom and make the rotation turn around it). **Center** (F) still turns the view around the
  selection, and a double-click on the background still shows the whole structure.
- **The selection stands out:** selected atoms are tinted magenta (it was a yellow close to Cd, Se and S) with a thick
  magenta outline, the same width at any zoom; where atoms in front hide a selected atom, it still shows faintly through
  them, so an atom deep inside a dot can be found. The outline pulses once when the selection changes or a tab with a
  selection opens. Renders and snapshots keep the tint and leave the outline out.
- **Optimize's tab looks as the structure's:** the same representations (spheres stay spheres, with their sizes, colors,
  hidden atoms and labels), slicing planes, view and selection, so the two tabs compare side by side.
- **Ribbon:** RMSD and RMSF moved to the Analysis tab, in one **Trajectory** group with RDF and PMF. The Calculate tab
  holds only **Energy (MACE)**; Plots over time stays in Analysis › Compare. When a tab's groups do not fit (a laptop
  screen, a wide side panel), the groups on the right get smaller first, as in Office: large buttons become small ones,
  then icons; every tab fits at 125 % and 150 % on a 1920 × 1080 screen beside the side panel.
- **A narrower live energy badge:** the ΔE badge and the plot of the moves under it are 250 px wide (up to about 440 px
  before). The second line has the lowest and the time of one energy, and says *from the reference* once a reference is
  chosen; the energy itself, the model and the device are in its tip.
- **The Plots panel on a small screen:** plots shrink down to 90 px, keeping their curves and scales; the panel opens
  about 220 px tall, closes while the start page shows and comes back with a structure.
- **One line of report over Build and Pack,** shortened with "…" (the whole report in its tip).
- **macOS: `kristyx file.xyz` frees the terminal at once,** as on Windows: the files go to Kristyx as from the Finder, so
  a Kristyx already open shows each in a new tab, and closing the terminal no longer closes Kristyx. The command-line
  modes (`--render`, `--script`, `--export`, ...) still run in the terminal and return their exit code.
- **The side panel's tables:** airy rows without a grid, the row under the pointer marked, values and defaults that read at a glance, and an empty table that says what to do. A dropdown opens from its cell when clicked; a page no longer holds a control per cell. Each pass of a post-treatment shows its options one per row, with tabs for several passes, instead of a table wider than the panel.
- **Buttons and cards:** a calmer set of buttons (primary, secondary, quiet Add and Remove), and the post-treatments as a plain list instead of boxes inside a box.
- **The Build page** no longer has a Builder section: there is one builder.
- **Smaller installers:** the macOS disk image uses LZMA compression and QD Builder's bundle leaves out what it never uses.
- **Names that say what a tool does:** Fit cell to lattice, Replicate cell, Show cell, Wrap into cell, Make molecules whole, Unwrap trajectory, Fill vacancies, Add trajectory / volume / results, Build nanocrystal, From this structure, From a CIF file, Scan facets, Pack molecules, Water droplet, Salt water, Dry air, Write Packmol input, Measure selected atoms, Clear measurements, Across cell edges, Plots over time, Overlay a structure, Slice the view, Slice through atoms, Combine volumes, Remove volume, Sticks (was Licorice; Python keeps 'licorice'), Color by, Hide hydrogens, Measurement labels, Panel follows the tab, Render engine; on the side panel too (Box around the atoms, Find empty sites, Print to terminal, Keep the other side, ...). The ribbon fits a 1920 px window (View's Panels buttons are small); narrower windows scroll it.
- **Playing a trajectory is fast again:** the checks that grey out Vacancies, Fit to lattice and Surface ran again on every new frame (seconds on large systems; 1.2.1.dev3 and dev4 played well under 1 frame per second). They now run once per structure and never during playback, and the lattice check looks at the 600 atoms nearest the middle, so an edit of a large system stays quick.
- **Multi-frame GRO files open much faster:** a new reader (any number of decimals) and, above 256 MB, frames read from disk as they are shown. A 380 MB, 400-frame file opens in 0.2 s instead of 5.7 s, with the same positions and boxes.
- **The selection expression boxes are gone** (the Select tab's Expression group and the Select page's card, now **Selection**: All, Invert, Clear). Select in the view or with the grow tools; the terminal's `select` still takes an expression.
- **The selection tools say what they select,** with the same names on the Select tab and the Select page: **Like the selected atoms** (Same type as selected, Same CN as selected, Same type and CN, Same type, surface only, Their whole residues, Their whole molecules, Their bonded neighbours), **Surface** (All surface atoms, Outer surface atoms), and Select all, Select none, Invert selection.
- **The + beside the tabs opens a new tab with the start page** (Open a file, Open a sample, the recent files), as Ctrl+T does, instead of the Open dialog.
- **Open starts in the folder of the file on show,** or the last folder used, instead of Windows' Home page. So do the other file dialogs without a folder of their own.
- **Leaving the Solvate tab gives the zoom back:** opening it zooms out to show the box to fill; leaving it now restores the earlier zoom (unless you zoomed since), so atoms stay where you click them.
- **Add to this structure is on the Edit tab** (Trajectory, Volume, Results), no longer on Home. The Edit tab's own History group went (Undo, Redo and Back to the start stay on Home and in the view's corner), and the Cell and Periodic tools buttons are small, so the tab fits.
- **The Volumes tab is part of Analysis:** its tools are the **Volumes** group of the Analysis tab (Plots and Overlay are now small buttons, so the tab fits).
- **Atom types and bonds is part of the Display page,** below the representations; **Display › Types and bonds** scrolls there.
- **Moving and turning atoms work as in 1.1.0 again:** in the move (rotate) mode a plain left drag moves (turns) the selected atoms, with no key held; holding ++m++ (++r++) and dragging works without the mode. 1.2.0 wanted the mode and the key together, and Windows ignores a touchpad while a key is down, so on a laptop nothing moved. A tap of ++m++ or ++r++ still turns the mode on and off.
- **In the move and rotate modes, a drag away from the selection turns the view:** only a drag that starts on a selected atom moves (turns) the selection, so you can move atoms, turn the view and move them again without leaving the mode. Over a selected atom the pointer becomes a hand (a rotate icon). Holding ++m++ or ++r++ still moves or turns them from anywhere.
- **The move and rotate keys work wherever the focus is:** ++m++ and ++r++ reached the view only while it had the keyboard focus, so after a click on a ribbon or panel button they did nothing. They now work anywhere in the window, except while typing in a text box. Turning a mode on gives the keyboard to the view, and Enter in a text box of the window (a selection, a number; not the terminal) gives it back, so ++m++ is no longer typed into the selection box last used. A key released after its press went to a text box no longer switches the mode off. Holding ++r++ in the rotate mode shows a rotate pointer.
- **Atom types follows the click:** clicking an atom shows its type in **Display › Atom types**, ready to recolor or resize.
- **Build nanocrystal and Pack molecules open their panels** and build or pack nothing on their own (on a fresh start, Build nanocrystal used to build CdSe at once): choose the material, molecules and sizes there, then click the panel's **Build** or **Pack**.
- **Licorice + spheres by default:** Ball and stick has thicker, licorice-like bonds (0.20 Å) and larger atoms (0.3 of the van der Waals radius), and every structure with bonds opens in it, metals and perovskites too (they opened as space-filling spheres, large ones as sticks). Spheres only for unbonded atoms, points beyond 2 million atoms.
- **Spheres + bonds: Atom size goes to 1.5** times the van der Waals radius (it stopped at 1).
- **Hide hydrogens and Hide water switch on and off:** a second click brings the atoms back (it did nothing, and only editing the selection text did), and the button shows while it is on.
- **Hover tips follow the new behaviour:** the move and rotate modes (drag a selected atom; elsewhere turns the view), Ball and stick as licorice + spheres, the corners of polyhedra, Hide hydrogens and Hide water; the Edit panel's line under Move and Rotate says the same.
- **Side panel pages carry their tab's name:** Display (was Representations), Select (Selection), Analysis (Measure) and Render (Render image).
- **Greyed out when they cannot work:** Vacancies and Fit to lattice without a crystal lattice (a molecule, a liquid), Surface and Type + surface without surface atoms (a bulk crystal filling its cell); the tooltip says why.
- **Licorice and ball and stick join only neighbours:** a bond guessed on the first frame is drawn only while its atoms are within their bond rule in the frame on show, so atoms that moved apart along a trajectory (or in a move in another frame) are no longer joined. Bonds written in the file stay.
- **Solvate › the region's size:** side lengths (or a radius) by default; **Size by a padding around the structure** is a tick (on in the Water box, Droplet and Saline presets).
- **Energies from the start:** the live badge, the Energy and forces plot and the dots count ΔE from the first energy of the
  moves, so a minimum found shows as a negative value (teal), the lowest marked; it was the height above the lowest seen,
  never negative.
- **Force arrows that shrink:** the arrow on each selected atom (now on by default) starts at the atom's surface and its
  length follows the force (about 1.4 Å at 1 eV/Å, never over 2.2 Å); near a minimum (under 0.05 eV/Å) a small teal dot
  shows instead. They were scaled so the largest was always 1.2 Å long.
- **One MACE for every tool:** Energy and forces, Energy map and Optimize run on the MACE that is already loaded (a second
  energy takes 0.1 s instead of 10 s on an RTX 3060 Laptop GPU), and MACE starts loading in the background when the
  Calculate tab or the Energy page opens. MACE also loads faster (6.5 s instead of 8.2 s): it no longer imports its
  training code (torchmetrics, torchvision, its plots); `KRISTYX_MACE_FULL_IMPORT=1` imports everything.
- **Install MACE in one step:** the model (MACE-MPA-0, 80 MB) downloads in the same window, after PyTorch and MACE.
- **Live energy starts again by itself** after Stop MACE (or installing MACE), at the next move; it asked to be turned off
  and on.
- **The Energy page:** the live energy's values, the Minima, the map and Optimize, each card's rarer settings in a closed
  **Advanced** (remembered); Back to the best, Reset the lowest and Move to the lowest became the Minima list; the
  ribbon's Optimize structure, Energy map and Find minima open their card, where the main button is.
- **The Plots panel's buttons:** the plot, its x axis, Fit and a **More** menu (zoom, Show in 3D, Save CSV, Copy table,
  removing plots).
- **RDF and PMF are on the Analysis tab** (Pairs), no longer on Calculate.
- **The active ribbon tab** is filled with the accent color.
- **The view's corner buttons are larger** (24 px icons), and **Back to the start** has its own drawing (a turn round to
  the start), no longer like Undo.
- **Solvate presets apply when chosen** (no Load button); a **droplet** reaches 20 Å beyond the structure (was 8 Å); a gas
  row says how its count comes (N = pV/kT: at 1 bar and 25 °C one molecule per 41,000 Å³).
- **Greyed-out buttons and icons are readable** (still lighter than the rest).
- **The side panel of the new GUI:**
    - Each page's cards are **sections**: a row with an icon, the title and a one-line summary of what is set; one is open
      at a time (the last one is remembered).
    - **Build** has five: Crystal, Shape and size, Surface, Post-treatments, Output and tools. **Build** stays pinned under
      the page with the last build's line.
    - The page follows the ribbon's tab. Tabs over the page show the tab's other pages: Display | Color bar,
      Atoms | Cell, Measure | Slice | Volumes | Overlay, Render | Light. They replace the column of 14 page icons.
    - **Motion:** pages slide in, sections and Advanced folds open and close smoothly, the side panel's check boxes are
      switches with a moving knob, dialogs fade in, and a line glides under the active ribbon tab.
- **Easy first, on every page:** the settings a regular user needs show; the rest wait under a closed **Advanced** in
  each card (remembered when opened). Buttons that were both on the ribbon and on a page stay in one place: the ribbon
  starts things, a page holds settings and results (Display's Style, Coloring and Material boxes, Select's
  buttons, Measure's modes, Cell's tools, the Render page's Snapshot and Movie, ...). Solvate's presets left the ribbon
  (the page's **Start from** has them); **Select solvent** and **Remove solvent** on the ribbon offer the solvent or the
  co-solvents. The Render page's own check boxes say they are for the render ("Ambient occlusion in the render").
  **Write Packmol input** left the Solvate tab (Python: `packmol_input()`). Minima have an icon of their own (energy
  levels, the lowest in green).


### Removed
- **The energy map** (the Energy page's section, the ribbon's Energy map, 2D map and Move to the lowest, the map window
  flat and in 3D, Show in 3D on the Plots panel, and Python's `energy_map()` and `move_to_lowest()`). The way to the
  lowest is estimated along the push; Minima and Go to the lowest no longer list a map's lowest point. A session saved
  with a map opens without it.

### Fixed
- **Found by testing 1.2.1.dev25** (7,147 damaged files, about 365,000 Python calls, real clicks and keys on the
  installed build):
    - **Damaged files:** a header that claims more atoms, frames or grid points than the file holds (XYZ, GRO, LAMMPS
      dump, DCD, XTC, TRR, POSCAR, NetCDF, ASE, DL_POLY HISTORY, AXSF, cube, CHGCAR, XSF) is refused with a message; it
      closed Kristyx or took up to 65 GB of memory. A small broken CIF no longer fills the memory, an animated XSF with
      blank lines opens (it crashed), and an extended-XYZ `Properties` entry with a huge column count no longer hangs.
    - **Values in files:** coordinates and cells that are nan, infinite or too large are refused, naming the atom (in a
      trajectory the frames before it stay; exports wrote "nan"). GRO keeps two-letter elements when the residue name
      differs from the atom name (Cd1, Se1 and Pb1 were read as C, S and P; Zn1 and Au1 as unknown).
    - **Periodic cells:** an unwrapped trajectory keeps its periodic cell; atoms more than a cell outside it turned
      periodicity off without a word (`distance()` 21.5 Å instead of 1.5 Å, coordination 0). A cell much smaller than
      the structure is not used as a periodic box, and the load line says so.
    - **CIF:** a P1 file's atoms stay where written (they were wrapped into the cell), two elements on one site are both
      kept, a 120,000-atom P1 file opens in about a second (it took 80 s), and Kristyx reads back its own CIF files (an
      exported `alanine_helix.pdb` came back with 267 of 270 atoms). Files behind paths over 260 characters open.
    - **Python:** a text with a broken Unicode character (`select('\ud800')`) raises an error instead of ending the
      program, and so do `rdf()` / `pmf()` with a huge `bins` and `planar_average()` with a huge `window`;
      `set_positions()`, `rotate_atoms(center=)`, `color()`, `set_cell()`, `fit_cell()` and `slice()` refuse nan,
      infinite and too large numbers; `set_positions()` updates the bonds and the coordination (frame 0).
    - **Python arguments:** `frames=`, `range=`, `repeat=` and `combine_volumes()` take lists as well as tuples; the
      keywords of the reference work (`set_positions(frame=)`, `set_property(frame=)`, `slice_planes(combine=)`, ...);
      wrong arguments raise TypeError or ValueError instead of SystemError; `overlay()` and `isosurface()` change
      nothing when they raise; `rmsd(reference=)` counts from 0 in its message; `set_property()` on no atoms says so.
    - **Terminal:** `render` started a billion samples when asked (now 1 to 100000); `cell`, `cell fit` and `addatom`
      refuse nan and infinite values; `rep add` with a selection that cannot be read adds nothing (it added a broken
      representation); `grow resname` selects every residue of the selected names (it did what `grow residue` does).
    - **Memory:** scripts and the command line no longer gain about 15 MB with every redraw of a 100,000-atom structure.
    - **Selections:** 700 nested parentheses or 2,500 chained `or` overflowed the stack and ended the program (chains of
      `or`, `and`, `not` and commas may be as long as needed); a wildcard with many stars no longer hangs; a slip in a
      list of numbers (`index 3- 5`, `index 10 t0 20`) is an error naming the word (it selected part of the range).
    - **Export:** exporting a trajectory onto itself (`--export traj.xyz traj.xyz`) keeps every frame (30 frames became
      1); every export writes a temporary file and then replaces the output, so a failed export leaves no half file;
      writing over the file a streamed trajectory reads from is refused; a CIF of a cell without volume is refused.
    - **Command line:** an option with one dash (`-info file`) is reported instead of opening the window; `--info` and
      the other modes name a missing or unreadable file; `--size 4294967360x48` is an error (it became 64x48), and a
      huge `--replicate` is refused (it was ignored). Two broken examples of the command-line reference are corrected.
    - **Sessions:** saving with other tabs open says that the session holds only the tab on show.
    - **Undo:** a tool that fails (wrap, make whole, unwrap, slab, fit to lattice, replicate, delete, box around the
      atoms, slicing plane through atoms, a relax drag) leaves Undo and Redo as they were (it emptied Redo). Undoing a
      delete brings back its measurements. After more edits than Undo keeps, **Back to the start** says it is not the
      structure as opened (it said "100 steps undone"). Moving atoms of a trajectory read from disk loads only that frame.
    - **Window:** the Radius box of Display › Atom types (and the arrow length, color range, color bar thickness, digits
      and values boxes) took `abc`, `-5` or `nan` without a word; a wrong entry now shows a note, and the box shows the
      value in use again. **Select solvent** and **Remove solvent** are greyed, with the reason, until something is packed; a fresh
      **Custom box** says "Choose a preset or add molecules first" over the greyed **Pack**.
    - **Texts and keyboard:** "1 atom selected", "1 bond", "1 type", "1 frame" (not "1 atoms"); a tab without a file is
      named by its title in the status bar; Alt+F opens the File menu, and icon-only buttons (playback, **+**, the
      ribbon's back button, group arrows, section rows) have names for screen readers.
    - **Side panel folds:** sections and **Advanced** parts open and close without a jump, a shake or a bounce: nothing
      above them moves and the rows below glide one way (closing Measurements › Advanced pushed the list's buttons down
      and back, opening MACE › Advanced made the card twitch for a frame, and an accordion's rows stepped back a pixel).
- **The Render page's icons match the ribbon:** Renderer shows Render engine's chip, Snapshot the camera, Image the
  render sphere and Movie the clapperboard (Movie showed the sphere and Image the camera).
- **Core/shell particles build:** a shell whose elements the core's formal charges did not name (a ZnSe or ZnS shell on
  CdSe: Zn, S) stopped QD Builder with "Cannot infer cation/anion for shell. Check CIF and charges." Each shell's
  elements now get their formal charges (its built-in material's, else the usual ion's: Zn +2, S -2, In +3, P -3, ...)
  when a build or the interface scan writes its recipe, and the Build page lists them in Formal charge as soon as a
  shell is added or its crystal changes, where they can be changed; an element with no known charge says so.
- **Playing an optimization adds no moves:** in a tab whose frames carry MACE energies (an optimization's path), showing
  another frame with Live energy on (playing, stepping, the time bar, a click on the plot) computed the energy again and
  added it as a move, so the Plots panel switched to the moves and every replay added the frames once more ("the latest
  30 of 120"). Now the frame's own energy shows on the badge (ΔE from the reference, without asking MACE), nothing is
  recorded and the plot stays the path's, with the frame on show marked. Moving atoms in that tab still makes moves.
- **The window fits a 15-inch laptop screen:** at 1920 × 1080 with 125 % or 150 % scaling it asked for up to 962 px of
  height, so it grew past the bottom of the screen and took the **Build** and **Pack** buttons, the plots and the status
  bar with it. It now needs at most 535 px (the hidden start page asked for its full height, the plots for 220 px).
- **The divider over the Terminal and the Plots follows the mouse,** pixel by pixel (162 to 413 px on a 15-inch screen at
  125 %), instead of jumping between two sizes or not moving at all.
- **The start page is never squeezed:** it shows as many recent files as fit, with a line saying how many more are in
  **File › Recent files**; the rows no longer run into each other and the subtitle and the drop hint are no longer cut.
- **Build:** the Crystal section's line follows the source (after *The structure on show* it still named the material
  picked before), and a narrow side panel's sideways scroll bar no longer covers the last row of a table.
- **macOS: Kristyx was missing from the Finder's Open With** (even under Other…): the app now declares the files it reads
  (by their extension, as an alternative app, so the default app stays) and opens the files the Finder hands it (Open
  With, a double-click, a file dropped on its Dock icon, `open -a Kristyx file.xyz`), each in a tab of its own.
- **Side panel cards cut at the bottom** (Energy › MACE with its Advanced open: Check and Stop MACE over the card's
  edge): a section stopped following its content after a change during its glide. Sections now grow with whatever their
  cards show (an Advanced opened, a longer line, a new row), during a glide or after it, and Advanced folds open without
  the rows overlapping.
- **The side panel's glides stuttered more and more:** from the first live energy move, the two badges in the view
  swapped places after every frame and kept the window repainting at the screen's rate. They are restacked only when out
  of order, and the window rests when nothing changes.
- **The Yes of a question was cut** ("(e:"): a dialog's default button grew bold and wider after its size was set. Dialog
  buttons keep one size and have room for their text.
- **Live energy slowed down after a smaller structure:** the GPU kept what the last structure needed, and a larger one
  then spilled out of the GPU's memory (on an RTX 3060 Laptop GPU, 18 s instead of 1.6 s per energy for 2,509 atoms).
  The helper now frees the GPU's memory when another structure comes.
- **The side panel follows the ribbon, and the ribbon the side panel:** choosing a tab shows its page (Calculate now
  shows the Energy page), and choosing a page (its icon, a launcher) selects its tab. The icons of the side panel have
  their names under them and say what each page is for.
- **A way out of the view:** a double-click on the background shows the whole structure again (as Reset view and the =
  key do). Zooming in stops before the camera goes deep into the structure.
- **QD Builder on the Mac** stopped with "pip install pymatgen[matproj]": the Mac bundle left out spglib's library (it
  sits in spglib/lib there, in spglib/bin on Windows), so pymatgen's symmetry did not load. The bundle keeps it, the
  bundle script checks that every compiled module finds its libraries, and a failure to load the builder's packages now
  says why. The local Mac build (tools/macos/build_dmg.sh) remakes the bundle when its script changes.
- **Each Python environment listed twice** on the Energy page when conda's folder was found under two spellings
  ("miniforge3" and "Miniforge3" are one folder on Windows and macOS).
- **The mouse wheel no longer changes values by accident:** scrolling over a dropdown, a slider or a number box changed its value with no notice (over the crystal list it changed the crystal), and a table under the pointer stopped the page. The wheel now glides the page; a value changes only when you open its dropdown or type in its box.
- **OSPRay denoised after every sample** instead of once at the end: with the denoiser on, a render takes a sixth of the time (34 s to 6 s at 1600 × 1200 and 16 samples on an 8-thread laptop), with the same picture.
- **OSPRay with the denoiser** handed OSPRay the address of a variable that ended before the render (it worked by chance on Windows; on Apple Silicon it crashed). OSPRay is also shut down before the program exits.
- **The Solvate region drawn whole:** zoomed out, only bits of its edges near the corners showed. The view's near and far
  planes followed the structure as Reset view last saw it; they now take in everything drawn (a region, the cell, energy
  map boxes, arrows, atoms moved since), at any zoom and in orthographic views. The region's lines stay at least a pixel
  wide when zoomed far out.
- **An atom showed as an empty ring** (the atoms behind it through the middle) after atoms were moved toward the camera
  (move mode, an optimization) or with the eye just outside it. Atoms stay solid at every zoom.

## 1.2.0 (2026-10-25)

Every bug found in 1.1.0 fixed, and new tools. The list of problems found in 1.1.0 and their fixes is tracked in `BUGS-1.1.1.md`; each fix has a regression test in `tests\`, run by `build.ps1`.

### New
- **Solvate › g/cm³:** a molecule's amount can be a density; Kristyx works out how many molecules fill the free volume of its region at that density (choosing the unit fills in the molecule's liquid density).
- **Solvate › a region for each molecule:** every molecule in the list can have its own region (box, sphere, shell or cylinder, around the structure or of a fixed size) and its own amount, set from the new Region column; the shared molecules stay out of it, and the view draws it in orange. Python: `{'methanol': {'amount': '0.79 g/cm3', 'region': {'shape': 'sphere', 'radius': 8}}}`.
- **Edit › Rotate atoms**, next to Move atoms: a tap on <kbd>R</kbd> turns the rotate mode on and off; in the mode, hold <kbd>R</kbd> and drag to turn the selected atoms about their centre. Moving and turning can follow each other in any order, and Undo takes each back.
- **Edit › Vacancies: choose the sites.** The empty sites are listed in the new Edit panel and drawn in the view (ticked green, others grey); tick them in the list or by clicking them in the view, tick a share of them at random, and fill only the ticked ones. Python: `fill_vacancies(percent=50)` (random, reproducible with `seed=`) or `fill_vacancies(sites=[0, 3])`; terminal: `fill Na 50%`.
- **Edit › Add atoms:** a table of atoms (element and x, y, z) added in one step, or **Place atoms**: each click in the view adds an atom, bonded to the atom clicked (on the side clicked) or in the plane through the centre of the view. Python: `add_atoms([('O', (x, y, z)), ...])`.
- **The Edit panel** in the side panel: move and rotate modes, Add atoms and Vacancies.
- **The atom counts in the view:** the lower right corner lists each element with a dot in its color, its count, and the total underneath. View › Atom counts hides it; renders leave it out. Python: `atom_counts()`.
- **Vacancies you can see and click:** the sites are drawn as bigger balls (ticked bright green, the others blue) with their numbers from the list; the atoms are drawn smaller and see-through while the sites are listed (Fade the atoms, the view only); a click reaches a site even behind an atom.
- **Selections joined with commas:** `element Cd and cn < 4, z > 10` selects the atoms of either; a comma inside a list of values (`element Cd, Se`) still only separates them. The Select tab and the Selection panel keep one Select button (Add and Remove are gone: join the selections with commas instead).
- **The side panel follows the ribbon:** choosing a tab (Build, Edit, Solvate, Display, Select, Volumes, Analysis, Render) shows its page in the side panel. View › Follow the tab turns it off.
- **Python:** `move_atoms(target, (dx, dy, dz))` and `rotate_atoms(target, degrees, axis=, center=)`, undoable.
- **Calculate › RDF over frames i to j:** g(r) averaged over any range of frames, not only all of them. Python's `rdf(frames=(i, j))` checks the frames and counts negative ones from the end.
- **Calculate › PMF:** the potential of mean force W(r) = −kT ln g(r) + c, from the RDF window or its own button: temperature, kJ/mol, kcal/mol, eV or kT, and where W is zero (the bulk, the end of the range, or the minimum). Python: `pmf()`.
- **macOS: the `kristyx` command.** Help › Command line › Install the kristyx command links it into /usr/local/bin (macOS asks for the password once); then `kristyx --render …`, `kristyx --help` and the rest work in Terminal as on Windows. The launcher is in the app (Contents/Resources/bin/kristyx). On Windows, Help › Command line lists the options too.
- **Plots: zoom.** The wheel zooms the x axis about the cursor (Shift: the y axis), a right-drag zooms to a box, a middle-drag (or Ctrl+drag) moves, and a double-click or Fit shows the whole plot; zoom buttons too.
- **Plots: Remove.** Take one plot or several (a checklist) off the plot list: calculations are deleted, other plots hidden until **Show the removed plots again**.
- **Calculate › RMSD colors:** the atoms colored by their deviation from the reference, frame by frame (per-atom data `rmsd`), with each frame's own color range or one range for the whole trajectory. Python: `rmsd(color=True, color_range='global')`.

### Changed
- **One place for each tool:** Edit › Atoms now holds every atom tool (Move, Rotate, Add atoms, Vacancies, Change element, Delete atoms), and the copies elsewhere are gone: Overlay only in Analysis › Compare (not Home), Change element and Delete atoms not on Display, Select or Home, Export only in File (not Build or Solvate), Undo not on Solvate, Trajectory and Results only in Home › Add to this structure (not Analysis), One bond per H with Types and bonds on Display (the Edit tab's Bonds group repeated it). The Periodic cell panel keeps its cell tools; Vacancies, Add atoms and Undo moved to the Edit panel.
- **Ribbon labels are never cut short** ("Re...te"): a tab wider than the window scrolls instead.

### Removed
- **The {100}-truncated III-V materials** of the Build tab (AlAs, AlP, AlSb, GaAs, GaP, GaSb, InAs, InP, InSb): 25 built-in materials remain, the III-V ones in plain zinc blende.
- **Ligand packing** on the Solvate tab (Ligand shell, the oleate and oleylamine presets, the per nm² and bound units, Python's `bind` and `anchor`): ligands on nanocrystals come from the Build tab's passivation. Ligand molecules are no longer in the Solvate library.

### Crashes and lost or corrupted data
- **Crash:** adding a trajectory whose per-frame column has the name of a value the structure already has (a LAMMPS dump with `q` onto a data file with charges) no longer crashes: the earlier frames keep their values, the new ones bring theirs.
- **Impossible cells:** `set_cell()`, the terminal's `cell` and the panels now share one check (lengths positive, angles between 0 and 180° that close). A NaN cell can no longer turn the positions into NaN.
- **Remove solvent** removes only the molecules the packer added (the atoms are marked, and sessions keep the mark). Molecules packed from a file or the selection get their own residue name, never the structure's.
- **XDATCAR** of a trajectory without a cell: one box for every frame, so the geometry no longer changes from frame 2 on.
- **Numeric LAMMPS types:** XYZ, extended XYZ, POSCAR, XDATCAR and CIF exports now stop with a clear message instead of writing type 1 and 2 (read back as H and He); LAMMPS data no longer invents masses of 1.0.
- **LAMMPS data** keeps charges, molecule IDs and velocities (atom style `charge`, `molecular` or `full`).
- **Multi-model PDB:** each model keeps its own CRYST1 cell (NPT trajectories).
- **Extended XYZ and dump:** data names with spaces or colons are written as one word (`partial charge` → `partial_charge`); per-frame energies are kept and no spurious `frame` series is added.
- **Undo:** type colors and radii set from Python or the terminal are their own undo step; the last 100 edits can be undone (was 12), and an undo that keeps the atoms keeps the selection.

### Wrong scientific results
- **Solvate: nothing inside the structure.** Free space is now where a solvent molecule can reach (a 1.4 Å probe rolling in from the region's edge): the gaps inside a crystal, a nanocrystal or a liquid already there stay empty (a water box around a CdSe dot put 94 waters inside it). A cell full of water no longer takes 93 more.
- **Solvate:** no bonds are guessed between packed molecules (Na⁺–O, Cd–O of water); a droplet or a box with `periodic=False` is no longer periodic; a structure larger than a fixed periodic box is refused with a message; amounts are read as written (`'50 molecules'`, `'0.9 mole fraction'`, `'150 mmol/L'`; unknown units are an error); a cylinder's length is its size along `axis` (`'X'` works, bad values are errors); short ligands (acetate) point outward too.
- **RDF:** the first peak is the first shell, not the highest one (NaCl averaged over frames: 2.8 Å and 6 neighbours, was 4.0 Å and 18).
- **Combine** refuses grids with the same number of points but another origin or spacing (it gave 0 everywhere).
- **Bader net charges** come whichever file is loaded first, ACF.dat or the CP2K output.
- `load_results()` returns the names that file loaded; `isosurface_info()` measures hidden volumes; `slice('atoms')` sets the current plane like the other modes, and a ninth plane is refused.
- **Selections:** `element As` (arsenic), `element Y`, `chain X/Y/Z` and residues named CN can be selected; `bonded to` counts atoms of the selection too (`C bonded to C`); `same residue as` gives whole residues.
- **Bonds longer than 4 Å** (Cs, Rb, Ba, lanthanides…) are found wherever the atoms are, can be set up to 6 Å and are drawn.
- **Representations** follow their data (a rep made before the charges were loaded fills in); a bad selection in `add_rep()` / `rep()` changes nothing; the automatic see-through look of polyhedra goes away with the next style.
- **Build:** a CIF with only the identity operation (P1) gets its symmetry from the atoms (GaAs: 964 atoms and charge 0, was 9,227 and +107); an empty particle is an error; a zero or negative aspect is refused. Vacancies are found across the periodic boundaries.
- **OpenGL orbitals:** the nearer lobe of a transparent isosurface is the one drawn (the + lobe covered the − lobe from every side).
- **Transparent PNGs:** opaque atoms are opaque again (depth cueing made them about 10 % see-through with OpenGL, Tachyon and OptiX).
- **Command-line renders** scale labels, measurement values and the color bar with the image size.

### Broken commands and window problems
- **Python:** `rmsd(plot=True)` and `rmsf(plot=True)` work (they raised SystemError, and Calculate › RMSD with the plot failed silently); `range=` takes a list as well as a tuple; `scan_facets(charges=…)` takes whole numbers written as floats (2.0) and refuses fractions; a failed `rep()` changes nothing (a style given with a bad value was applied).
- **Frames count from 1** everywhere outside Python: the terminal's `frame n` and the command line's `--frame N`, like the time bar, `--frames` and the docs. `--frame`, `--frames` and Python's `frame=` / `frames=` refuse frames that don't exist, and negative numbers in Python count from the end (`frame=-1`, `frames=(-5, -1)`).
- **Sessions** work in `--info`, `--select` and `--export`, as everywhere else.
- **Terminal `export`** writes to paths with spaces, with or without quotes.
- **Labels:** hiding the measurement labels (View › Labels, `labels(False)`, `--no-labels`) no longer hides the atom labels.
- **Overlay:** `overlay(frame=n)` overlays a frame of this trajectory even while a file is overlaid.
- **The window fits smaller screens:** the ribbon's pages scroll when the window is narrow, the side panel runs the whole height of the window, and the side panel scrolls instead of setting a minimum width (the window could not be narrower than 1600 px). The first window fits the screen.
- **Help** › Python, Selection language, Controls and Graphics open in a window that scrolls and fits the screen.
- **Graphics:** on laptops with two GPUs, Kristyx asks for the dedicated one (NVIDIA or AMD) for the 3D view and OpenGL renders.
- **Greyed buttons:** the Selection and Periodic cell panels grey out what needs a selection or a cell, as the ribbon does; the ribbon's Replicate needs a cell; Pack is greyed when there is nothing to pack. The Render panel greys out engines that aren't installed.
- **Build panel:** "The structure on show" follows the structure: its elements, charges and centres update after a new file or an edit.
- **Delete atoms:** <kbd>Delete</kbd> and <kbd>Backspace</kbd> delete the selected atoms wherever the keyboard focus is (they worked only while the 3D view had it).
- **Move atoms:** a tap on <kbd>M</kbd> turns the move mode on and off; in the mode, hold <kbd>M</kbd> and drag to move the selected atoms, and without <kbd>M</kbd> the mouse turns, pans and zooms as usual (holding <kbd>M</kbd> did nothing).
- **Plots:** the Plots button hides and shows the plot panel (it stayed on show).
- **OpenGL images and movies** leave out the guides of the view (the Solvate region's outline), as the other engines do.
- **Solvate presets** (Water box, Droplet, Saline…) say what they do: they set up the Solvate panel, and Pack packs. The guide says so too.
- **Ribbon and theme:** two-line labels are no longer cut off ("Change element", descenders); the arrow of split buttons is drawn; radio buttons are round; a checked button that is greyed out no longer looks pressed. Plots of values that are never negative (g(r), counts) start at 0.

### Validation and messages
- **Command line:** every value is checked and a wrong one stops with a message that names the option (`--dpi 0`, `--size abc`, `--fps 0`, `--iso abc`, `--key 100`, an unknown option…), instead of the whole usage or a silent default; `--help` exits with 0. `--export` needs a known extension or `--format` (it wrote a PDB into `out.txt`). `--iso -0.02` draws the negative lobe, `--iso-volume N` works on its own. Images must end in `.png` (or `.pov`), movies in `.mp4`, `.gif` or `.png`; an MP4 smaller than 34 × 34 px says so, and FFmpeg's encoder line no longer shows. A `.pov` scene keeps `--transparent` and no longer says "rendered with OpenGL". A `--sel` that matches nothing is an error.
- **Python:** `light()`, `zoom()`, `rotate()`, `movie()` (which now takes `transparent=`), `opacity=`, `scale=`, `type_radius()`, `slab()`, recipes (whole-number charges, `surf_tol` ≥ 0, a warning for unknown keys and for conflicting centre options), `solvate()` (tolerance 0.3–10 Å in `dry_run` too, a density above 0) and `overlay()` (`fit=`, `show=`, numbers) refuse values out of range. Frames out of range are an IndexError everywhere (`property(…, 99)` gave the last frame), and Python's messages count from 0. `pick(None)` selects nothing; `distance(0, 0)` is an error; functions that need a structure say so; elements are read in any case (`'si'`); `replicate(1, 1, 1)` adds no undo step.
- **Terminal:** numbers are checked (`measure 0 x`, `volume iso abc` read them as 0); a command with too few words shows its usage; `color r g b` needs a selection; `surface open 2.0` keeps its probe radius; `light` takes the Lighting panel's ranges; a command that arrives while one runs is refused.
- **Files:** PDB cells start at 0, as GRO and POSCAR ones (a cell origin shifted the atoms); the Open dialog lists `*.xdatcar`; a trajectory that ends inside a frame says how many frames it read; `export … selected` with nothing selected is an error; a dropped XDATCAR adds its frames like other trajectories; `new_tab(path)` with an unreadable file leaves no empty tab; the Recent list shows the system's separators. Per-frame tables take their column names from the header; per-atom tables may start with labels such as `Cd1`; volumes with the same name get the file's name or a number.
- **Solvate:** the Packmol input names its own file, uses short molecule file names and writes no `-0.000`; the panel shows the preset it started from, and the last packing's report only on that system's tab; Show region zooms out to the region; saved mixtures keep `/ , ;` in their names; a packing that needs far more room than the region has is refused at once (it ran for minutes); clearer messages for a sphere of radius 0 and a gas in a liquid.
- **Build:** a missing recipe file and a crystal that is not a CIF say so.
- **Pictures and analysis:** the macroscopic average uses exactly its window (a window narrower than the grid spacing averaged 3 planes); GIF frame delays keep the frame rate (24 fps played at 25); measurement guides keep their color in small OpenGL images (the outline turned them black); faint specks of alpha at the edges of OptiX and OSPRay transparent renders are gone.
- **Docs and help:** `grow` modes, `rep style dynamicbonds`, `slice(index=…, atoms=…)`, `--version` and the output of `--info` and `--select` are documented; what a slab's layers and vacuum are; the size nc-builder reports; {221} is polar too. Hints name the ribbon (Display › Color, Select › Outer surface).

## 1.1.0 (2026-10-22)

### A new interface (Qt 6)
- **Modern and light:** a ribbon (Home, Display, Select, Edit, Build, Solvate, Volumes, Analysis, Calculate, Render, View) with a File menu.
  - The small arrow beside a group opens its full settings in the side panel.
  - Double-click a tab to fold the ribbon away.
- **Side panel:** pages for representations, selection, atom types and bonds, measurements, slicing planes, the periodic cell, the nanocrystal builder, solvate, volumes, overlay, color bar, lighting and render settings, chosen from an icon rail.
- **Tools that fit the data:** buttons that need something not yet loaded (a trajectory, a volume, forces, per-atom data, a cell, a selection) are greyed out. Their tooltip says what turns them on.
- **Welcome page** with recent files.
- **Docks:** the terminal and the plots can be moved, tabbed or floated.
- **Building:** `build.ps1 -Qt` builds the Qt version (Qt 6.5 or later) and its installer (`build.ps1 -Qt -Version 1.1.0`). The classic Win32 version still builds.

### Calculate (a new ribbon tab)
- **RMSD** of the selected atoms (all atoms without a selection) in every frame, against the first frame or frame n. Each frame is superposed on the reference first (optional).
- **RMSF:** how far each atom moves around its average position over the trajectory. It can color the atoms (per-atom data `rmsf`).
- **Radial distribution function g(r)** between two groups (all atoms, the selection, or an atom type), with the first peak and the coordination number.
  - It follows the trajectory as it plays, or averages every frame.
  - In a periodic cell, pairs are measured to the nearest image.
- RMSD and RMSF need a trajectory; their buttons are greyed out without one. Python: `kristyx.rmsd()`, `kristyx.rmsf()`, `kristyx.rdf()`.

### Build (a new ribbon tab): nanocrystals
Cuts a nanocrystal out of a crystal and passivates it to zero charge: the group's nc-builder (QD_Builder), rewritten in C++. The same recipe gives the same particle, atom for atom, in a fraction of a second.
- **Crystal:** 34 built-in materials with their preset recipes (II-VI, III-V and IV-VI zinc blende, wurtzite and rock salt, CsPbX₃ perovskites), a CIF file, or the structure on show (its cell).
- **Shape:** Wulff facets (Miller indices, surface energies γ, each with its symmetry family or as one oriented facet) or a sphere. The size is given in unit cells or as a radius in Å, with an aspect along a, b, c for platelets and rods.
- **Polar facets:** a facet can be cation-rich or anion-rich; the builder picks the orientation that exposes that layer and checks the cut. The facet scan tells which families are polar.
- **Centre:** one particle per charged species (each centred on an atom of it), chosen species, or a shifted origin. Atoms left without bonds are pruned.
- **Passivation:** bond lengths calibrated on the bulk crystal; under-coordinated surface atoms removed or swapped for an X-type placeholder ligand (Cl by default); then, while the charge is positive, surface cations come off or ligands go on the vacant anion sites of the lattice (on-top, bridging and, on II-VI zinc blende, hollow sites). At zero charge, ligands move where they repair more bonds.
- **Recipes:** nc-builder's YAML format, read and written.
- **Output:** each particle opens in its own tab. Save XYZ + JSON writes the files nc-builder writes (a manifest with counts, charge and sizes).
- **Python:** `kristyx.build_nanocrystal(material='cdse_zb')`, `build_nanocrystal('recipe.yaml', crystal='InP.cif', out='inp.xyz')`, `nanocrystal_materials()`, `nanocrystal_recipe()`, `scan_facets()`.
- The classic Win32 version has it under Edit > Build. The old Build tab (atoms, cell, periodic tools, bonds) is now called Edit.
- Post-treatments (facet reconstruction, alloying, ligand exchanges) and core/shell particles are not in it yet.

### Solvate (a new ribbon tab)
Packs molecules around the structure on show, in the spirit of Packmol, with Kristyx's own fast packer. The system opens in a new tab.
- **What to pack:** a library of 36 molecules (14 solvents, 10 gases, 6 ions, 6 ligands), a structure file, the selected atoms, or the structure of another tab. Long chains (hexane, octadecene, oleate) come in several liquid-like shapes.
- **How much:** a mole fraction of the liquid (its density from the molecules, or your own), a number of molecules, a concentration in mol/L, or ligands per nm² of surface. Gases are ideal gases at a pressure and temperature.
- **Where:** a box (periodic for MD), a sphere (a droplet), a shell, a cylinder, or the structure's periodic cell (the vacuum of a slab). Each region fits around the structure with a padding, or takes a fixed size. The panel draws it in the view; renders leave it out.
- **Ligand shells:** anchors (carboxylate oxygens, amine nitrogens, thiolate sulfurs) sit on the structure's surface, whatever its shape, and the chains point outward. The surface area for ligands per nm² is measured from the structure.
- **Presets:** water box, water droplet, saline (0.15 M NaCl), dry air, humid air (50 %, 25 °C), oleate and oleylamine shells, oleate in toluene. Mixtures can be saved and used again.
- **Every pair of atoms from different molecules ends at least the tolerance apart** (2.0 Å by default). A 100,000-atom water box takes about 2 s.
- **Output:** File > Export (PDB, GRO, XYZ, CIF, POSCAR, LAMMPS data), or a Packmol input with the molecules' XYZ files.
- **Tools:** trim a box to a sphere (a droplet), select or remove the packed solvent. Undo restores the deleted molecules.
- **Python:** `kristyx.solvate({'water': 1.0, 'na': '0.15M', 'cl': '0.15M'}, padding=10)`, `packmol_input()`, `solvent_library()`, `solvate_presets()`, `trim_sphere()`, `remove_solvent()`, `select_solvent()`.
- The classic Win32 version has the same packing under Edit > Solvate.

### Building and editing
- **Move atoms:** hold M and drag the selected atoms (or Edit > Move atoms). Undo restores them.
- **Slicing plane through atoms:** 3 or more selected atoms give the plane through them; 2 give the plane through both, seen edge-on. Python: `kristyx.slice('atoms')`.
- **Selection by type + surface:** the surface atoms of the selected types.
- **Representation of the selected atoms:** "Selected atoms" in the Representations panel makes one, so their color, material or size can change on their own.
- **Dynamic bonds:** a style that finds the bonds again in every frame, with the usual bond rules or a cutoff length (`bond_cutoff`), for bonds that form and break.

### macOS
- **A Mac version:** one program for Intel and Apple Silicon Macs (macOS 12 or later), as a disk image (`Kristyx-<version>-macOS.dmg`) with Python 3.13, the samples and the same features as on Windows.
  - Renderers: OpenGL and Tachyon (and POV-Ray when installed); OSPRay is not in the Mac build yet, and the NVIDIA renderers are Windows only.
  - The test builds are signed ad hoc: the first launch needs System Settings > Privacy & Security > Open Anyway (the disk image explains it).
- Built by GitHub Actions (`.github/workflows/macos.yml`, `tools/macos/`).
- The disk image and the app carry the license, the third-party notices and the license texts.

### Install and terminal
- The Qt installer adds Kristyx to PATH and installs `Kristyx.com`. In a new terminal, `kristyx --render ...` (or any command-line mode) waits for the result, prints it and returns its exit code.
- `THIRD-PARTY-NOTICES.txt` lists Qt and the FFmpeg libraries of Qt Multimedia (LGPL), and their license texts are installed in the `licenses` folder.

### Fixes
- After slicing, File > Export opens its options every time and can write only the atoms the slicing planes keep (on by default). Python: `export(..., sliced=True)`.
- The Qt window no longer starts the NVIDIA engines (OptiX, VisRTX) just to fill the Render menu; they start when they render. This saves about 500 MB of memory.

### Under the hood
- The shared core no longer needs Windows: files, settings, PNG images, text, movies and libraries go through small interfaces. This is the groundwork for Linux and macOS versions.

### Renders
- **Transparent backgrounds:** PNG images with an alpha channel, from every renderer. Antialiased edges, glass, labels and the color bar blend into any page or slide.
  - Available as `--transparent`, `kristyx.render(..., transparent=True)` and `render ... transparent` in the terminal, and in the Render settings.
  - MP4 and GIF movies keep their background; PNG frames are transparent.

## 1.0.0 — first public release

Kristyx opens structures, trajectories and the results of quantum-chemistry calculations, and turns them into figures and analyses.

### Structures and trajectories
- **Reading:** PDB, mmCIF and crystal CIF, XYZ and extended XYZ, GROMACS, LAMMPS data and dumps, VASP POSCAR/CONTCAR/XDATCAR and DCD.
- **Writing:** PDB, GRO, XYZ, extended XYZ, CIF, POSCAR, XDATCAR and LAMMPS, for all frames or a range, all atoms or a selection.
- **Large trajectories** are read from disk as they play.
- **Tabs and sessions:** each file opens in its own tab; sessions are saved as `.kristyx`.
- **Smart drag and drop:**
  - trajectories, volumes and results that belong to the structure on show attach to it;
  - other files open in new tabs;
  - a structure with the same atoms asks: new tab, add its frames, or overlay;
  - Shift and Ctrl force the choice.

### Representations and selections
- **Styles:** spheres, ball and stick, licorice, points, arrows and coordination polyhedra.
- **Coloring:** element, chain, residue, B-factor, index, coordination number, molecule, position or per-atom data, with five color maps and a fully configurable color bar.
- **Materials:** standard, matte, glossy, metallic, glass and cartoon.
- **Selections:** a VMD-style language, with coordination numbers, surface atoms, `within`, `same … as` and `bonded to`, and periodic-image aware in crystals.

### Analysis
- **Bonds:** coordination numbers with bond lengths per element pair; a hydrogen keeps only its closest bond.
- **Measurements:** distances, angles and dihedrals through the nearest image, plotted over time.
- **Overlay** of two structures (another file, tab or frame) with RMSD, displacement colors and arrows, and a best fit.
- **Crystal tools:**
  - lattice fit and seamless replication;
  - surface slabs from Miller indices;
  - vacancies;
  - wrap, make whole and unwrap.
- **Editing** with undo and redo.

### Quantum-chemistry results
- **Volumes:**
  - Gaussian cube, VASP CHGCAR/LOCPOT/ELFCAR/PARCHG and XSF;
  - isosurfaces with both lobes and periodic tiling;
  - one volume colored by another, maps on slicing planes, planar averages, and difference and spin densities.
- **Per atom:** CP2K Mulliken, Löwdin and Hirshfeld charges and spins, Bader, DDEC6, VASP magnetic moments, and tables.
- **Per frame:** CP2K `.ener` energies and temperature, the CP2K `.cell` cell of each frame, and XYZ-comment energies.
- **Forces and velocities** as arrows, with known units and a unit switch (Ha/Bohr, eV/Å, kcal/mol/Å; a.u., Å/fs, m/s) and an automatic arrow length.
- **Plots over time:** energies, temperature, the max/RMS/mean force, and the cell lengths and volume, against frame or time; legend entries show or hide each curve.

### Figures, movies and scripting
- **Renderers:** OpenGL, Tachyon, OSPRay, NVIDIA OptiX, NVIDIA VisRTX and POV-Ray.
- **Images:** the DPI is stored in rendered PNGs; labels and the color bar appear in every renderer.
- **Movies:** MP4, GIF and PNG frames, including turntables about any axis.
- **Scripting:** a Python 3.13 terminal with the `kristyx` module, built-in commands, and a headless command line for batch work.
