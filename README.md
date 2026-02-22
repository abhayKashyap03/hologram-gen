# HoloDeck: Generative 3D + Computer Vision Workbench

## Project Overview
HoloDeck is a recreational web application designed to bring Generative AI and physical interaction together. Inspired by sci-fi interfaces like *Iron Man's Jarvis*, it simulates a "holographic workbench" where users can:

1.  **Imagine:** Provide a text prompt for a 3D object.
2.  **Materialize:** An AI generates the 3D model in real-time.
3.  **Visualize:** The model renders as a dynamic "hologram" with unique visual effects.
4.  **Interact:** Use webcam-based hand tracking to grab, rotate, and scale the hologram in mid-air.

## Key Features
*   **AI-Powered 3D Generation:** Create 3D models from simple text prompts.
*   **Immersive Holographic Display:** Objects are rendered with transparency, glowing edges (Fresnel effect), visual glitches, and self-illumination.
*   **Intuitive Hand Interaction:** Control holograms using hand gestures detected by a webcam, including cursor mapping and a "pinch-to-grab" mechanic.
*   **Sci-Fi Aesthetic:** The user interface and visual design follow a cyberpunk, high-tech, and HUD-inspired theme with deep blacks, neon cyans, and electric purples.

## Development Roadmap (Phases)
1.  **The Visualizer:** Focus on building the 3D scene and holographic rendering effects.
2.  **The Eye:** Implement robust hand-tracking and 2D-to-3D cursor mapping.
3.  **The Generator:** Integrate AI models for real-time 3D asset generation from text.
4.  **The Polish:** Add sound design, particle systems, and a captivating "Fantasy User Interface."

## Setup and Installation
To set up the development environment:

1.  **Prerequisites:** Ensure Python and Conda are installed.
2.  **Conda Environment (Recommended):**
    ```bash
    conda create -n holodeck python=3.9 # Or your preferred Python version
    conda activate holodeck
    ```
3.  **Install Dependencies:**
    ```bash
    uv pip install -r requirements.txt
    ```
    *Note: This project uses Uvicorn as an ASGI web server for potential future web integrations.*

## Outline
<div align="center">
  <img src="./images/project-outline.jpeg" style="transform: rotate(-90deg); width: 30%;" />
</div>
