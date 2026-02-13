# Digital FX Modeler

A real-time digital audio effects modeler built with the JUCE framework.

This project aims to implement a modular multi-effects processor featuring core audio effects such as distortion, compression, reverb, and chorus, along with utility controls like gain, panning, and volume. A built-in spectrogram will visually represent how each effect manipulates the audio signal in real time.

The project is currently being developed while following the official JUCE tutorials to gain a deeper understanding of the framework and audio plugin architecture.

---

## Features (Planned & In Progress)

### Core Effects

**Distortion**
- Soft clipping  
- Hard clipping  
- Waveshaping (future expansion)

**Compression**
- Threshold  
- Ratio  
- Attack  
- Release  
- Makeup gain  

**Reverb**
- Room size  
- Damping  
- Wet/Dry mix  

**Chorus**
- Rate  
- Depth  
- Feedback  
- Mix  

**Future Effects (Possible Additions)**
- Delay  
- Phaser  
- Flanger  
- Equalizer  

---

### Utility Controls

- Input Gain  
- Output Volume  
- Stereo Panning  
- Wet/Dry Mix (Global & Per Effect)

---

### Visualization

- Real-time waveform display (optional)  
- Spectrogram  
  - FFT-based frequency visualization  
  - Displays how effects manipulate the frequency spectrum  

---

## Project Goals

- Develop a strong understanding of:
  - Digital Signal Processing (DSP)  
  - Real-time audio programming  
  - Plugin architecture (VST3/AU)  
  - Parameter management and automation  
- Build a scalable and modular effect chain  
- Create a clean and intuitive user interface  

---

## Architecture Overview (Planned)

**AudioProcessor**
- Handles DSP processing  
- Manages the effect chain  
- Controls parameters via AudioProcessorValueTreeState  

**AudioProcessorEditor**
- UI components  
- Sliders, knobs, and visualization  
- Spectrogram rendering  

**Effect Modules**
- Each effect implemented as a separate class  
- Individual processing per module  
- Chainable architecture  

---

## Tech Stack

- C++  
- JUCE Framework  
- JUCE DSP module (FFT, filters, utilities)  
- VST3 / AU Plugin Format  

---

## 12-Week Development Roadmap

### Weeks 1–2: Foundations
- Complete JUCE basic plugin tutorial  
- Understand:
  - processBlock  
  - Audio buffers  
  - Parameter layout  
- Create a basic gain plugin  

**Milestone:** Working gain + volume control plugin  

---

### Weeks 3–4: Distortion Module
- Implement:
  - Hard clipping  
  - Soft clipping  
- Add UI controls  
- Implement wet/dry mix  

**Milestone:** Functional distortion effect  

---

### Weeks 5–6: Compression Module
- Implement:
  - Envelope follower  
  - Gain reduction  
  - Threshold / Ratio / Attack / Release  
- Add gain reduction meter  

**Milestone:** Fully working compressor  

---

### Weeks 7–8: Reverb and Chorus
- Use JUCE DSP reverb class or implement a basic algorithm  
- Implement chorus using delay modulation  
- Improve UI layout and parameter organization  

**Milestone:** Multi-effect chain operational  

---

### Weeks 9–10: Spectrogram and Visualization
- Implement FFT analysis  
- Create real-time spectrogram component  
- Optimize performance  

**Milestone:** Visual feedback system working  

---

### Week 11: Optimization and Testing
- CPU usage profiling  
- Bug fixes  
- Parameter smoothing  
- Preset system (if time permits)  

---

### Week 12: Final Polish and Documentation
- UI improvements  
- Code cleanup and comments  
- Write final documentation  
- Prepare demo session  

**Final Deliverable:** Fully functional multi-effects plugin with visualization  

---

## Future Improvements

- Modular drag-and-drop effect ordering  
- Preset saving/loading  
- MIDI-controlled parameters  
- Oversampling for distortion  
- Standalone application version  

---

## Status

In development.  
Currently following the official JUCE tutorial to solidify framework fundamentals.
