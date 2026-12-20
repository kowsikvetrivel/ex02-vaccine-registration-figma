# Safe Vax: Vaccine Registration Design

A responsive design for booking a vaccine slot at a rural health center in three steps: choose a slot, confirm details and receive a QR code.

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

## Prototype links
| Screen | Button | Opens |
|---|---|---|
| Choose slot | Select slot | Confirm details |
| Confirm details | Confirm & proceed | QR code |
| Confirm details (mobile) | Back | Choose slot |
| QR code | Back to Home | Choose slot |

## Files
- `Figma_Import/`: the screens as SVG files. Drag them into a Figma design file to edit them.
- `Screen_Previews/`: the screens as pictures

The name, ID and booking shown are sample data.

---
25ITC11 Web Frameworks lab, Experiment 2
