# Safe Vax: Vaccine Registration Design

A responsive design for booking a vaccine slot at a rural health center in three steps: choose a slot, confirm details and receive a QR code.

**Figma file:** https://www.figma.com/design/os0wnOMVsaKpvLaRpGXSSt

## Mobile
![Mobile screens](Screen_Previews/All_Mobile.png)

## Desktop
![Desktop screens](Screen_Previews/All_Desktop.png)

## Design choices
- One task per screen, with a "Step 1 of 3" progress bar
- Filled circle for available, empty circle for full
- Large text and buttons for users who are new to smartphones
- Mobile screens are stacked. Desktop screens show the calendar and details side by side
- The QR code can be saved and used without internet
- In Figma, the screens use Auto Layout and shared components (button, slot, day, field, calendar)

## Prototype links
| Screen | Button | Opens |
|---|---|---|
| Choose slot | Select slot | Confirm details |
| Confirm details | Confirm & proceed | QR code |
| Confirm details (mobile) | Back | Choose slot |
| QR code | Back to Home | Choose slot |

## Files
- `Figma_Import/`: first version of the screens as SVG files, before Auto Layout was added in Figma
- `Screen_Previews/`: pictures of the final Figma screens

The name, ID and booking shown are sample data.

**Lab record:** [Ex02_Vaccine_Registration_Figma.pdf](Ex02_Vaccine_Registration_Figma.pdf)

---
25ITC11 Web Frameworks lab, Experiment 2
