
Design 3 mobile screens (390x844) for MoonRent, a car rental app in Almaty, Kazakhstan. Create them in Figma with Auto Layout everywhere, named layers, and reusable components with variants.

Screens:
1. Search (Home): search form (city, dates, pick-up point), gold "Search" button, bottom navigation with 4 tabs (Search, My trips, Favorites, Profile).
2. Results list: filter chips (price, transmission, seats), car cards with photo, name, total price like "45 000 ₸", deposit marked separately.
3. Car details: photo gallery, price breakdown (rent, deposit, insurance, mileage limit), cancellation rules, gold "Book" button.

Variables (tokens):
- color/primary #0B2545, color/secondary #0E7490, color/accent #F5B700 (only for main CTA), color/bg #F4F7FA, color/success #15803D, color/error #B42318
- Font: Inter. H1 28/36 Bold, H2 22/28 SemiBold, Body 16/24 Regular, Caption 13/18 Regular
- Corner radius 12, spacing 8/16/24

Components with variants: Button (Primary/Secondary, Default/Disabled), Input, CarCard, FilterChip (Selected/Unselected), NavTab (Active/Inactive).

Touch targets at least 44x44, text contrast at least 4.5:1, prices like "45 000 ₸". Layer names like Header, Search/Form, Card/Price.