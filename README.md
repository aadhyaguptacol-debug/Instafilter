Instafilter 🖼️✨

An iOS photo-editing and filter application built with SwiftUI, Core Image, and PhotosUI that lets users import images, apply real-time filters, tune parameters, and export their creations.

📱 About The Project

Instafilter is a native iOS image-processing app built with SwiftUI. It bridges modern declarative UI components with Apple's Core Image framework so users can pick photos from their library, experiment with visual filters, adjust intensity and effect parameters via sliders, and save or share the final result.

This project showcases practical iOS media workflows, including PhotosPicker integration, CIContext / CIFilter pipelines, reactive state updates, and share-sheet exporting.

🛠️ Built With

SwiftUI — Declarative interface for image previews, filter selection sheets, and parameter controls.

Core Image — Hardware-accelerated image filtering and processing (CIFilter, CIContext, CIImage).

PhotosUI — Native photo library picker (PhotosPicker) and PhotosPickerItem loading.

Swift — State management, filter configuration, and image rendering helpers.

Xcode / iOS SDK — Development, SwiftUI Previews, and Simulator/device testing.

✨ Features

Photo Library Import: Select photos directly from the device library using PhotosPicker.

Real-Time Filter Adjustments: Fine-tune filter intensity, radius, scale, or center properties with responsive sliders.

Multiple Built-In Filters: Switch between Core Image effects (such as crystallize, edges, Gaussian blur, pixellate, sepia, vignette, and unsharp mask).

Live Preview: View updated results immediately as filters or sliders change.

Save & Share: Export processed images back to the Photos library or share them via the system share sheet.

Adaptive UI: Supports Light and Dark Mode as well as safe-area layouts across iPhon
📂 Project Structure

Instafilter/
├── InstafilterApp.swift    # App entry point
├── ContentView.swift       # Main photo canvas, sliders, filter picker, and export actions
├── Assets.xcassets         # App icon and color assets
└── Info.plist              # Photo library usage descriptions (if configured)
