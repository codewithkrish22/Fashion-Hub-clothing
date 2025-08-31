# Offers Implementation Plan

## Information Gathered:
- Current product structure in `src/data/products.js` already supports discounts with `discountPercentage` and `price` fields
- `ProductCard.jsx` displays discounts with original price, discounted price, and discount badge
- `SwipeBanner.jsx` is a generic banner slider that can be modified to show offers
- No existing offers system - products have individual discounts but no festival/seasonal offers

## Plan:
1. **Create Offers Data Structure** (`src/data/offers.js`) ✅ COMPLETED
   - Define offer types (Diwali, Holi, etc.)
   - Include offer details: name, description, discount percentage, applicable categories/products, validity dates
   - Add offer banners/images

2. **Update SwipeBanner Component** ✅ COMPLETED
   - Modify to display festival offers instead of generic slides
   - Add offer-specific styling and call-to-action buttons
   - Include offer validity dates

3. **Enhance ProductCard Component** ✅ COMPLETED
   - Add offer badges for festival offers
   - Show offer-specific messaging (e.g., "Diwali Special")
   - Highlight products with active offers

4. **Add Offers Filter in ProductGrid** ✅ COMPLETED
   - Add filter option to show products with active offers
   - Display offer countdown timers if applicable

5. **Update App.jsx** ✅ COMPLETED
   - Import and integrate offers data
   - Pass offers data to relevant components
   - Add offers section to main page

## Dependent Files to be edited:
- `src/data/offers.js` (new file) ✅
- `src/components/SwipeBanner.jsx` ✅
- `src/components/ProductCard.jsx` ✅
- `src/components/ProductGrid.jsx` ✅
- `src/App.jsx` ✅

## Followup steps:
- Test offer display and filtering
- Add backend API endpoints for offers management (if needed)
- Implement offer expiration logic
- Add admin panel for managing offers
