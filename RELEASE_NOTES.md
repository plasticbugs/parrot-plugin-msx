Changes since 0.1.2:

- Fixed stray garbage tiles. Now and then the console read a byte of a frame's picture wrong off the cart, and that tile stayed wrong until the game drew it again. The cart now serves the console with the same bus loop as the other emulators, which waits for two matching reads of the address before it answers.
- Anything the console still gets wrong is put right within about a second. Each frame the cart sends a slice of the picture again, along with one of the video chip's settings.
- The note after RESET has three more counts at the end, like `MSX 60/s 0L 4.2ms p0 s0 h0`. They show how often the bus loop caught a bad read.
- Fixed stray tiles and wrong border colours on consoles without the Super Game Module. The cart now answers the console on time while the emulator is busy.
