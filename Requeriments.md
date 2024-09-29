
# Updated Requirements and Steps for the Paraxial Beam Simulation Project

## Phase 1: Project Setup & Environment
1. **Requirement 1.1: Project Structure**
    - **Objective**: Set up a clean, modular directory structure to integrate the newly analyzed scripts.
    - **Details**:
        - Create and organize folders: `entities/`, `interfaces/`, `services/`, `utils/`, `app/`, and `tests/`.
        - Ensure the folder `utils/` includes beam propagation and ray tracing scripts.

2. **Requirement 1.2: MATLAB Environment**
    - **Objective**: Ensure MATLAB is correctly set up to handle the project.
    - **Details**:
        - Ensure that the necessary MATLAB toolboxes (e.g., Symbolic Math, Optimization) are installed.
        - Install any add-ons required from the extracted scripts, such as `export_fig` and `tight_subplot`.

---

## Phase 2: Core Beam Model Integration
3. **Requirement 2.1: Create and Integrate the `ParaxialBeam` (Gaussian Beam) Class**
    - **Objective**: Integrate and modify the **Gaussian beam** files into the core simulation model.
    - **Steps**:
        1. Use `physicalGaussianBeam.m` to calculate key beam parameters (e.g., intensity, phase).
        2. Implement methods for **beam waist**, **phase shift**, and **radius of curvature** in the `ParaxialBeam.m` class using scripts like `waistPhysicalGaussianBeam.m` and `radiusPhysicalGaussianBeam.m`.
        3. Incorporate **phase shifting** logic using `phasePhysicalGaussianBeam.m`.

4. **Requirement 2.2: Integrate the `HermiteGaussianBeam` Class**
    - **Objective**: Incorporate the **Hermite-Gaussian beam** model using the analyzed scripts.
    - **Steps**:
        1. Use `hermitePhysicalGaussBeam.m` to define the Hermite-Gaussian beam structure.
        2. Add methods to compute the beam intensity using Hermite polynomials (`hermiteSolutions.m` and `hermiteg.m`).
        3. Implement **phase shifts** for Hermite-Gaussian beams with `hermitegz.m`.

---

## Phase 3: Service Layer for Beam Properties
5. **Requirement 3.1: Update `BeamService` Class for New Models**
    - **Objective**: Extend the `BeamService` class to calculate and visualize beam properties for both Gaussian and Hermite-Gaussian beams.
    - **Steps**:
        1. Add support for calculating **beam waist**, **intensity profiles**, and **phase shifts** for Hermite-Gaussian beams using the newly integrated scripts.
        2. Implement beam property calculations using the imported methods from `entities/ParaxialBeam` and `entities/HermiteGaussianBeam`.

---

## Phase 4: Ray Tracing and Beam Propagation Utilities
6. **Requirement 4.1: Integrate the Ray Tracing Utility**
    - **Objective**: Incorporate ray tracing and optical field propagation using the extracted scripts.
    - **Steps**:
        1. Use `paraxialPropagator.m`, `getPropagateOpticalField.m`, and `getPropagateRay.m` to implement the propagation of both Gaussian and Hermite-Gaussian beams.
        2. Modify the `ray_tracing.m` utility to account for higher-order modes using the Hermite-Gaussian beam model.
        3. Add visualizations to track the wavefront evolution and phase using **`AdvancedColormap.m`** and **`unwrap_phase.m`** for handling phase wrapping.

---

## Phase 5: Visualization and Plotting
7. **Requirement 5.1: Extend Visualizations for Beam Simulations**
    - **Objective**: Improve visualizations for the beam simulations using advanced plotting functions.
    - **Steps**:
        1. Use `tight_subplot.m` to arrange beam plots in a clean and concise manner.
        2. Apply **`plotCircle.m`** to visualize beam cross-sections.
        3. Integrate **`AdvancedColormap.m`** for better phase and intensity visualization.
        4. Use **`unwrap_phase.m`** to handle phase discontinuities when visualizing beams.

8. **Requirement 5.2: Apply Ray Tracing and Propagation Visualization**
    - **Objective**: Visualize the ray tracing and beam propagation with phase shifting and wavefront changes over distance.
    - **Steps**:
        1. Modify the ray tracing script to include **radius of curvature** and **beam waist** calculations dynamically.
        2. Plot intensity and phase shifts for the propagating beams using both **Gaussian** and **Hermite-Gaussian beams**.

---

## Phase 6: Application Scripts and Tests
9. **Requirement 6.1: Main Application Script for Beam Simulations**
    - **Objective**: Implement the main application script to run the **Gaussian** and **Hermite-Gaussian** beam simulations.
    - **Steps**:
        1. Modify `main.m` to allow users to select between Gaussian and Hermite-Gaussian beams.
        2. Include functionality for plotting both intensity and phase profiles.

10. **Requirement 6.2: Ray Tracing and Propagation Application**
    - **Objective**: Create a separate script for ray tracing and beam propagation visualizations.
    - **Steps**:
        1. Add functionality to track and plot the **wavefront phase** and **beam waist** as the beam propagates.
        2. Implement subplots for visualizing the beam properties over time, using `tight_subplot.m`.

11. **Requirement 6.3: Unit Testing for Core Functionality**
    - **Objective**: Write unit tests to validate core beam properties and ray tracing.
    - **Steps**:
        1. Test **beam waist** and **phase shift** calculations for both Gaussian and Hermite-Gaussian beams.
        2. Verify ray tracing and optical field propagation for both beam types.
        3. Ensure phase unwrapping works correctly when visualizing the wavefronts.

---

## Step-by-Step Implementation Plan
1. **Step 1: Set up the directory structure** with appropriate folders (`entities/`, `services/`, `utils/`, etc.) and initialize key files.
2. **Step 2: Integrate Gaussian beam scripts** (`physicalGaussianBeam.m`, `waistPhysicalGaussianBeam.m`, etc.) into the `ParaxialBeam.m` entity.
3. **Step 3: Integrate Hermite-Gaussian beam scripts** (`hermitePhysicalGaussBeam.m`, `hermitegz.m`) into the `HermiteGaussianBeam.m` entity.
4. **Step 4: Update the `BeamService.m`** to handle both Gaussian and Hermite-Gaussian beam calculations.
5. **Step 5: Implement the ray tracing logic** using `paraxialPropagator.m` and `getPropagateRay.m` in the `ray_tracing.m` utility.
6. **Step 6: Extend visualization scripts** to include advanced plots using `plotCircle.m`, `AdvancedColormap.m`, and `tight_subplot.m`.
7. **Step 7: Create the main application script** (`main.m`) to simulate beam propagation and another script for ray tracing (`main_ray_tracing.m`).
8. **Step 8: Write unit tests** to validate beam property calculations and ensure ray tracing is functioning as expected.

---

### Summary
These updated requirements, combined with the analyzed files, provide a clear roadmap for integrating and enhancing the **Paraxial Beam Simulation** project. The new steps focus on incorporating the existing Gaussian and Hermite-Gaussian beam models, improving ray tracing capabilities, and expanding visualizations for better understanding and analysis of beam propagation.