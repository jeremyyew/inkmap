# Changelog

All notable changes to inkmap. Newest first. One entry per pushed version.
No personal data here: no tattoo records, images, artist or studio names, or placements.

## v0.174 (2026-12-20)
- Planned tattoos render at the same opacity as existing tattoos on the body (the planned fade is removed). The planned label and filter are unchanged.

## v0.173 (2026-12-20)
- Tattoo edit mode: the camera opens farther out around the tattoo. The body wheel and the recenter button stay visible and usable, and the tour is hidden.

## v0.172 (2026-12-20)
- Tattoo edit mode: the scroll wheel no longer resizes or rotates the tattoo, so it zooms the camera again. Two-finger pinch no longer resizes the tattoo; it still rotates it. Size changes only through the edit panel and drag handles.

## v0.171 (2026-12-20)
- Tattoo first tap: the red highlight now uses the tattoo's own decal in the highlight layer, so it draws where the "tap to focus" hint shows.

## v0.170 (2026-12-20)
- Reverts the v0.168 neck change. The skin above the back strap line is drawn again; that change cut the wrong faces.

## v0.169 (2026-12-20)
- Tattoo first tap: the tattoo itself gets a pulsing red highlight, shown with the "tap to focus" hint.

## v0.168 (2026-12-20)
- Male body: skin above the back strap line at the neck and shoulders is hidden in the render, so it no longer shows through the tank. Skin mesh and tattoo placement are unchanged.

## v0.167 (2026-12-20)
- Tattoo detail overlay: background about 30 points more opaque, and the connector line, dot and card outline use the accent red.

## v0.166 (2026-12-20)
- Male tank: the front navel dimple is smoothed out of the tank, so the navel no longer shows through.

## v0.165 (2026-12-20)
- Body wheel: the translucent band runs to the screen edge and fades out there.

## v0.164 (2026-12-20)
- Body mesh, Geometric: lines about 50% thicker.

## v0.163 (2026-12-20)
- Body mesh, Geometric: horizontal lines on arms and legs are evenly spaced (no more pairs), one ring set instead of two overlapping.

## v0.162 (2026-12-20)
- Body mesh, Geometric: arm and leg lines about half as dense, for a cleaner web.

## v0.161 (2026-12-20)
- Male tank: thicker, with an outer layer about 7 mm off the skin and a thin inner layer, so it drapes off the body.

## v0.160 (2026-12-20)
- Body mesh, Geometric: dash spacing and dash length now match the topo lines.

## v0.159 (2026-12-20)
- Body mesh (was Body grid): Geometric lines are thinner and less dark.
- Clothes: the "Grid" toggle is removed. The body lines are controlled by Body mesh only (Topo, Geometric, None).

## v0.158 (2026-12-20)
- Body grid, Geometric: dashes are longer with smaller gaps.

## v0.157 (2026-12-20)
- Body grid, Geometric: fixes the shader error that stopped the grid from drawing at all (a reserved word was used as a function).

## v0.156 (2026-12-20)
- Body grid, Geometric: lines are thick enough to show again on the phone (they had become sub-pixel and vanished).

## v0.155 (2026-12-20)
- Body grid: new "None" option hides the body lines entirely.

## v0.154 (2026-12-20)
- Body grid, Geometric: arms and legs have denser lines (horizontal, vertical and meridian).

## v0.153 (2026-12-20)
- Body grid, Geometric: lines are dashed, so the rings, meridians and vertical lines break into short segments.

## v0.152 (2026-12-20)
- Body grid, Geometric: thinner and denser lines overall, with extra horizontal and vertical lines on the arms and legs, so it reads more like a spider-web suit.

## v0.151 (2026-12-20)
- Touch tap highlight: the first tap always shows a glow in the tattoo's own shape straight away, then swaps to the finer outline once the tattoo image is ready. Fixes the highlight not showing on the first tap.
- Add ?debug to the address to show a small line on screen with what the last touch tap detected.

## v0.150 (2026-12-20)
- Body grid, Geometric: a regular web over the body, evenly spaced rings every 5 cm plus 40 evenly spaced vertical lines around the body, with thin lines.

## v0.149 (2026-12-20)
- Settings: new "Body grid" dropdown. Topo (the default, unchanged) keeps the current topo lines. Geometric draws an even mesh-style grid over the body: evenly spaced rings around the body plus vertical meridian lines. The choice is remembered on this device.

## v0.148 (2026-12-20)
- Settings panel fits the phone screen: it is capped to the screen width, its rows wrap, and the Grid, Top, Bottom and other toggles are smaller.
- Settings and refresh buttons in the header are the same size and spaced like the other header buttons.
- Body wheel fades out sooner after you stop touching it (about 1.2 s instead of 2.5 s).

## v0.147 (2026-12-20)
- Tattoo highlight follows the tattoo's own outline: the tap and hover highlight is a glow and thin outline shaped like the tattoo, not a filled red box. Grouped pieces highlight together with the same shape.
- The highlight pulses while a tap is held on a tattoo on touch.
- Edit mode: the edited tattoo keeps the same outline highlight, a little weaker than the list highlight, instead of a filled box.

## v0.146 (2026-12-20)
- Grouped tattoos highlight together: the first tap (and hover on desktop) lights up every piece in the group.
- Touch: the second tap on a grouped tattoo opens the group view instead of a single piece.

## v0.145 (2026-12-20)
- Tattoo edit: up, down, left and right nudge buttons in the edit panel move the selected tattoo along the body in small steps. Hold to repeat. Step size scales with the tattoo's on-screen size.
- Tattoo edit: the edited tattoo keeps a highlight, a little weaker than the list highlight, while it is being moved or resized.
- Grouped tour view: tapping an individual piece on the body focuses that piece (and switches to its card if needed), instead of doing nothing.
- High-tech overlay: artist, studio, date and other details use the mono font again. Only the tattoo name stays gothic. Tattoo notes are italic.

## v0.142 (2026-12-20)
- High-tech overlay: artist, studio, date and other details use the mono font again, as before v0.137. Only the tattoo name stays gothic.
- Overlay notes are italic.

## v0.141 (2026-12-20)
- High-tech overlay: only the tattoo name uses the gothic font. Artist, studio and other details are back in the normal font.

## v0.140 (2026-12-20)
- Tattoo decals and their red edit outline no longer cut off at the boundary between body segments (upper arm, forearm, thigh, shin, ribs, back of calf). The projection reaches around curved limbs, and faces turned away from the tattoo are dropped, so the piece and its outline stay whole on either side of the seam.

## v0.139 (2026-12-20)
- Female top: slightly looser (about 3%), so it drapes just off the skin, with a thin inner layer for thickness.
- Neckline and strap edges cleaned up on the female top.

## v0.138 (2026-12-20)
- Touch tap highlight stays on: the first tap on a tattoo now shows the pulsing glow and outline with the "tap to focus" label. A phone was clearing the highlight right after the tap.

## v0.113 (2026-12-20)
- Camera framing fits what it shows: tattoos and groups are framed from their real size and spread against the visible area (free of panels), with margin, in tour mode and when selecting a group or piece. Fixes groups spread across the body being cut off, mostly on phones.
- Zoom-out limit while viewing a tattoo no longer pulls the camera closer than the fitted distance.

## v0.112 (2026-12-20)
- Holo view is now a real see-through: the body is translucent with topo lines kept, and tattoos on the back show from the front (and the reverse).

## v0.111 (2026-12-20)
- Removed the white waistband from the briefs.

## v0.137 (2026-12-20)
- Tattoo names on the overlay labels use the inkmap gothic font (Pirata One), as the tour titles do.
- Tattoo tour title and names are 20 percent larger.

## v0.136 (2026-12-20)
- Touch: the first tap on a tattoo highlights it with a pulsing glow and a "tap to focus" label. A second tap on the same tattoo focuses on it. Tapping elsewhere ends the highlight.
- Small tattoos are easier to pick when zoomed out: taps and clicks look around the pointer (a 16px touch area, 7px for mouse).

## v0.135 (2026-12-20)
- Tattoo edit mode: a two-finger pinch resizes and rotates the tattoo only when the touch started on the tattoo. Otherwise the pinch zooms and rotates the camera. A one-finger drag still moves the tattoo only when it starts on it.

## v0.134 (2026-12-20)
- Body wheel and tattoo tour fades run the full length of their bars, so they reach the edges with no flat section.

## v0.133 (2026-12-20)
- Body wheel: only the selected body part word is touchable and scrollable. The rest of the bar passes touches and drags through to the 3D view, so that space rotates the body.

## v0.132 (2026-12-20)
- UI panels, header, tour bar and body wheel are 30 percent more transparent again (background tints cut to 70 percent of the previous values). Text and borders are unchanged.

## v0.131 (2026-12-20)
- Body wheel: the translucent band behind it is removed (no blur, no tint), and it fades to fully transparent when the wheel is idle.

## v0.130 (2026-12-20)
- Shadows: the floor shadow now comes from a fixed light, so the view-following light no longer casts a ghost copy of the body.

## v0.129 (2026-12-20)
- Tour counter and recentre button sit the same 12px distance from their edges of the tour bar, on desktop and phone, with iPhone safe areas.

## v0.128 (2026-12-20)
- Key light is 10 percent brighter again, for both normal and holo view.

## v0.127 (2026-12-20)
- Skin is matte: less specular shine on the body in normal and holo view.

## v0.126 (2026-12-20)
- Key light is 10 percent dimmer again, for both normal and holo view.

## v0.125 (2026-12-20)
- Tattoo tour: the "Tattoo tour" title and tattoo names use the inkmap gothic font (Pirata One), as in the logo.

## v0.124 (2026-12-20)
- Body part bar: when it fades out, its background and glow go fully transparent, so only the selected body part label stays visible and nothing blocks the view.

## v0.123 (2026-12-20)
- Body shoulders are narrower, about 6 percent less width at the shoulder line.
- Holo view: the body is neutral grey instead of warm tan, so it reads as see-through glass and the lines and tattoos keep their own colours.

## v0.122 (2026-12-20)
- Chest topo lines are about 20 percent sparser again, so the chest reads less dense than the rest of the body.

## v0.121 (2026-12-20)
- Tattoos show a hover highlight in normal view (a thin glow and outline around the clickable area), removed when the pointer leaves.
- Tour wheel: the default Tattoo tour option now sits exactly on the red line, on desktop and phone, from first load.

## v0.120 (2026-12-20)
- Scene lights are 10 percent dimmer overall, for both normal and holo view.

## v0.119 (2026-12-20)
- Lighting follows your view: the main and fill lights now come from the direction you look, so the side facing you is lit evenly and the crane is no longer dark. Same in normal and holo view, with no extra cost on phones.
- Holo view: the glow layer is off, so no warm bloom sits on the see-through body.

## v0.118 (2026-12-20)
- Holo view: the skin's glow is removed, so the body reads as plain see-through shading with the topo lines.
- Topo lines: about 10 percent sparser on the chest and about 5 percent denser on the rest of the body, so density is more even.

## v0.117 (2026-12-20)
- Briefs sit a little lower, leaving a band of bare skin between the tank top and the briefs.
- Tank top edge pushed a few millimetres off the skin at the shoulders and neck, so it no longer shows patches over the straps.

## v0.116 (2026-12-20)
- Topo on the chest: concentric rings around the chest centre instead of the three-plane pattern.
- UI panel backgrounds 30% more transparent again (each opacity x0.7, from v0.115).

## v0.115 (2026-12-20)
- Body wheel bar: its translucent band fades to transparent at all four edges, not only the words.
- Topo centres: more and finer rings (quarter-, eighth- and sixteenth-step) so the empty holes at muscle centres fill in.

## v0.110 (2026-12-20)
- UI panel backgrounds 30% more transparent (each panel opacity x0.7).
- Topo contours fill the empty patches at muscle centres: where lines spread apart, half- and quarter-step lines fade in.

## v0.109 (2026-12-20)
- Tank top is now plain black (same black as the briefs).

## v0.108 (2026-12-20)
- Tank top is now plain: one solid colour, no hem trim or shading marks.

## v0.107 (2026-12-20)
- Mobile layout fix: added the viewport meta tag and doctype, so phones get the phone layout instead of a zoomed-out desktop page. The page only adapted inside claude.ai, which supplied these itself.
- Subtitle hidden on screens 480px wide or less so the version badge fits.
- GitHub Pages deploy workflow: publishes only the app files (index.html, Babylon scripts, body meshes, LICENSE).

## v0.106 (2026-12-20)
- Local store: IndexedDB persistence with JSON import and export, so the app runs outside claude.ai.
- Subtitle added.

## v0.105 (2026-12-20)
- Store interface with ClaudeStore backend (no behaviour change).
- Topo contour density +20%.
- Lower UI panel opacity.

## v0.104 (2026-12-20)
- Removed the tank-top collar tube that poked up around the new head.
- Topo contour density +20%.

## v0.103 (2026-12-20)
- Holo view is now a checkbox toggle.

## v0.102 (2026-12-20)
- Hollow toggle on the whole-body view.

## v0.20 to v0.101
Built as a claude.ai artifact before this repo existed; no detailed log. Known milestones:
- v0.99 to v0.101: head replaced with the MakeHuman mannequin head; neck wings removed.
- v0.74: topo dashed contour grid.

## v0.19 (2026-12-14)
- Settings gear in the top menu opens a small panel with Show (All / Current / Planned), Clothes and the Masc / Fem body switch; those controls left the header and overlay.
- "Layouts" renamed "Versions" (version picker, Version options, + New version), at the top left with the body-part wheel and Recenter below it.
- Tour starts on a "Whole body" card ("Swipe to start the tour"); the counter reads Start, then 1/n.
- Name set to lowercase "inkmap.io".
- Tattoo cutouts redone: solid, more saturated ink with clean anti-aliased edges; pinholes, specks, hairs and edge streaks removed while keeping inner detail.

## v0.17 (2026-12-14)
- Renamed to Inkmap.io, subtitle "Tattoo log and visualizer".
- Fitted clothes with clean edges and hem trim: masc tank and high-cut briefs; fem crop top and briefs.

## v0.16 (2026-12-14)
- Highlight and Edit button only in Edit mode. Pull-to-refresh removed; Refresh button stays.

## v0.15 (2026-12-14)
- Draggable phone bottom panel that snaps to collapsed, half or tall.

## v0.14 (2026-12-14)
- Tour: single counter, status tag by the name, white thumbnails, only logged details.

## v0.13 (2026-12-14)
- Tour bar styled like the body-part wheel.

## v0.12 (2026-12-14)
- Scroll-linked tour: camera follows the swipe; card opacity follows the swipe.

## v0.11 (2026-12-14)
- Front view on load; Recenter; header wraps; Add tattoo in Edit mode; clothes checkbox; Masc / Fem switch.

## v0.10 (2026-12-14)
- Full-screen 3D with translucent overlays; body-part wheel; Tour and Edit modes; undo/redo with last three saved positions; social handle field; light mode only; faceless heads.

## v0.9 (2026-12-14)
- Warmer skin and studio lighting; flicker-free editing.

## v0.8 (2026-12-14)
- On-body editing: tap, Edit, drag, pinch/scroll, twist; fine-step edit bar.

## v0.7 (2026-12-14)
- Babylon.js engine; swivelling camera; first garments; Tour and List tabs.

## v0.6 (2026-12-14)
- Body-part focus with camera lock; female body option.

## v0.5 (2026-12-14)
- Minimalist studio redesign on a drafting grid.

## v0.4 (2026-12-14)
- First clothes toggle; version number in the app.

## v0.3 (2026-12-14)
- Realistic MakeHuman (CC0) body; tattoo log; layouts; Claude drafts.

## v0.2 (2026-12-14)
- Fixed "Could not load the body model".

## v0.1 (2026-12-14)
- First version (as "Tattoo body map"): mannequin body with tattoo decals traced from photos.
