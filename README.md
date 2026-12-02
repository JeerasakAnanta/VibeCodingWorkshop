# VibeCodingWorkshop

Materials for a "vibe coding" workshop: building a web app quickly with Next.js and Express, focused on flow rather than heavy theory (the Thai repository description reads "Build Fast with Next.js & Express - build websites quickly, focus on the flow, not on heavy theory").

## Contents

- `Prompt.txt` - an example AI prompt asking for a Thai Restaurant Reservation System. It specifies:
  - Stack: Next.js 14+ (App Router), PostgreSQL, Prisma, Tailwind CSS, React hooks / Server Actions.
  - Public pages: landing page with popular dishes, a menu page, and a "Book a Table" form (name, phone, date/time, guest count).
  - Admin panel (protected): menu CRUD and reservation management with statuses PENDING, CONFIRMED, COMPLETED, CANCELLED.
  - Prisma models: `MenuItem`, `Booking`, `Admin`.

## Usage

Copy the contents of `Prompt.txt` into an AI coding assistant and iterate on the generated project.

This repository does not contain application source code yet.

TODO: document the workshop agenda and any Express examples once they are added.
