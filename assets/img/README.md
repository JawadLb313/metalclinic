# Photos

## In use

| File | Where |
|---|---|
| `hero.webp` | Hero, right side (a banner above the headline on phones). Licensed stock photo (Freepik / Magnific): chalked hands on a loaded barbell. Graded to the site's muted warm tone. |
| `train-1to1.webp` | One-to-One Personal Training. Licensed stock photo: a trainer spotting a bench press. Same grade. |
| `nutrition.webp` | Nutrition Coaching. From the gym's carbs post, with its text box removed. |
| `train-online.webp` | Online Coaching. Licensed stock photo: a phone on a tripod filming a squat. Same grade. |
| `smallgroup.webp` | Small-Group Personal Training. The "Stronger Every Rep — Small Group PT" graphic, unchanged apart from upscaling. Shown uncropped. |
| `room.webp` | Cover of the gym-tour card in "Why people stay". The brass "Iron Oak Fitness" plaque (another gym's name) was painted out. |
| `band-plates.webp` | Background of the closing "Built in silence." banner. Licensed stock photo of bumper plates on a rack, warm black-and-white. |
| `reel-dose.webp` | "The method" strip, left frame. AI-generated weight stack, graded to warm black-and-white with the pin recoloured brand gold. |
| `reel-work.webp` | "The method" strip, middle frame. AI-generated lifter on a cable machine, same grade. |
| `reel-detail.webp` | "The method" strip, right frame. AI-generated cable-handle close-up, same grade. |
| `og.jpg` | The preview image shown when the site link is shared (WhatsApp, Instagram, Facebook). Built from the GymDemo logo and wordmark. |

## Removed on purpose

The old logo, the real coach's photo, the client side-profile photo and the dumbbell
banner (it showed the old gym's lit sign) were replaced with the stock photos
above when the gym was renamed GymDemo. The logo is now drawn in code (see the
main README).

All before/after photos (the coach's and the clients'), the client results section,
and the hip-thrust photo were taken off the site at the client's request. The
"100 lb" story is now told in type in the About section instead.

## Adding a photo later

The only program without a photo is Transformation. To add one to a program, drop the file in this folder and put this
inside that program's `<div class="body">` in `index.html`, before the text:

    <div class="photo"><img src="/assets/img/FILE.webp" alt="What the photo shows"></div>

and remove `body--text` from that `<div class="body body--text">`.
Aim for about 1000px wide, `.webp` or `.jpg`, under 200 KB.
