# Introduction

Welcome to the final-project-Holmberg18 wiki!

_Goal_: To successfully port an existing character driver and application from QEMU to a physical Raspberry Pi Model B, demonstrating the complete embedded software lifecycle from build to deployment.

_Motivation_: To gain hands-on experience with cross-compilation, hardware debugging, and integrating custom code into a production-style embedded Linux image.

# Diagram

<img width="2284" height="3444" alt="image" src="https://github.com/user-attachments/assets/9a8dae25-d860-436a-b11e-4dc9899df9c1" />

1. Host Computer: The development machine where the custom Buildroot image is cross-compiled. The final image generated is written to a SD card for booting the Raspberry Pi. During development, the `scp` command will be used to quickly transfer updated application and driver changes for fast and iterative development and boosting the speed of the test cycle.
