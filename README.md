# Campus Shelf — Bookstore A

A simple e-commerce **demo** for a student web-development assignment. This is not a real store and is not affiliated with NJIT.

## How to run

Open `index.html` in a browser. It works with GitHub Pages and requires no installation or build step.

## What it does

- Shows 10 selected books in a responsive grid
- Searches by title, author, or ISBN with live suggestions
- Filters books by subject
- Opens a detail page for each book
- Adds books to a cart, adjusts quantities, and saves the cart in browser `localStorage`
- Shows a demo checkout form, UPS Worldwide Expedited shipping text, Apple Pay / PayPal **simulation** choices, and an on-screen confirmation

## Important limitations

Sample prices and imagined popularity are **not** verified NJIT sales data. Book covers are fetched from Open Library by ISBN; if unavailable, the site displays a text cover. Book ISBNs should be checked against the exact edition before using this data for any real sales. The shipping method is displayed for demonstration; shipping is free in this prototype. No payment is processed, no email is sent, and nothing is shipped. The order number is fixed at `88156` to match the demo assignment. The cart is stored locally in the browser, but names, email, addresses, and full orders are **not** stored or transmitted.

## Possible user stories

1. As a student, I want to search by title, author, or ISBN, so I can find a specific book.
2. As a student, I want to browse by subject, so I can discover relevant books.
3. As a student, I want to review a book's details and add it to my cart, so I can plan a purchase.
4. As a student, I want to change quantities and reload my cart, so I don't lose my choices.
5. As a student, I want to complete a demo checkout, so I can see a confirmation and order summary without making a real purchase.

## Testing ideas

- Use keyboard only to navigate and search.
- Try a phone-sized screen.
- Add two copies of a book; reload; check that the cart still has two copies.
- Test one book from each subject.
- Submit the checkout with invalid email and missing fields; confirm validation blocks submission.
- Ask a classmate to find a specific book, add it, and complete the demo checkout without help.