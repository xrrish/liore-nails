**English** · [Bahasa Indonesia](README.id.md)

# Lioré Nails

![The booking page, with treatments on the left and the appointment summary on the right](docs/cover.jpg)

Booking website for a nail studio in Indonesia. Customers pick a treatment, choose the studio or a home visit, and secure the slot with a deposit.

**[Visit liore.my.id](https://liore.my.id)** (in Indonesian)

> **Preview only.** This is a personal project, so the source code is private.

## What it does

| Virtual try-on | Nail size from a photo |
|---|---|
| ![Try-on page with nail designs to choose from](docs/try-on.jpg) | ![Nail size page with three steps](docs/nail-size.jpg) |
| Shows a design, shape and length on your own hand, from a photo or the camera | Measures nails for press-on sets, using a coin in the photo for scale |

- Photos for the try-on and the nail size stay on the visitor's device
- Press-on catalogue with ready stock and pre-order
- Queue page, and booking lookup by code or QR

<img src="docs/phone.jpg" width="260" alt="The booking page on a phone">

The try-on's nail model was trained on the nails_segmentation dataset (Roboflow Universe, CC BY 4.0).

**Built with** React and vinext, served through Cloudflare.
