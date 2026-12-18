# Product Classification: Reviewer Instructions

250 product names. Allow about 1 hour. You can stop and return to it.

Use `kappa_reviewer_workbook.xlsx`. It holds these instructions, the categories, and a dropdown for each name.

1. Work alone. Do not look at the study code, results or anyone else's ratings, and do not discuss names with anyone until you are finished.
2. Open the Review sheet. Fill in only the yellow cells. Column C is required, and column D is optional.
3. For each product name, choose what kind of product it is from the dropdown in column C. Use the Categories sheet for definitions.
4. Judge the product by its main intended use.
5. Names were cleaned by computer: lower case, no punctuation. Some are misspelled, cut off or run together.
6. A web search of up to about a minute is fine for an unfamiliar name. Do not guess from the brand alone if the brand sells many kinds of product.
7. If two categories fit, choose the main use and add a short note in column D.
8. If you cannot tell, choose unclassified. It is the only option outside the 17 categories.
9. Do not sort the sheet, or add, delete or edit IDs or names.
10. Enter your initials and the date, save the workbook, and return the whole file.

If you cannot use the workbook, fill in `human_category` in `kappa_reviewer_sheet.csv` with a code exactly as written below, and keep `id` and `product_name` unchanged.

## Categories

| Category | Use for |
|---|---|
| `deodorant` | Underarm deodorants and antiperspirants |
| `depilatory` | Hair removal creams, waxes and strips; razorless shave products. Not shaving cream used with a razor |
| `eye_lash_brow` | Mascara, eyeliner, eyeshadow, lash and brow products, lash serums, eye creams |
| `feminine_hygiene` | Feminine washes, wipes, douches and other intimate-area products |
| `fragrance` | Perfume, cologne, body mist |
| `hair_care` | Shampoo, conditioner, styling products, hair oils, hair masks, scalp products. Not hair color or chemical straightening |
| `hair_dye_bleach` | Hair dyes, bleach, lighteners, developers, hair color kits and their parts |
| `hair_relaxer_straightener` | Relaxers, chemical straighteners, keratin or smoothing salon treatments, perms, texturizers. Not everyday shampoo or conditioner |
| `lip` | Lipstick, gloss, lip balm, lip plumpers |
| `makeup` | Foundation, concealer, blush, bronzer, primer, face powder |
| `nail` | Polish, gels, acrylics, cuticle and nail treatments |
| `oral` | Toothpaste, mouthwash, whitening strips, denture products |
| `skin_care` | Face and body creams, lotions, cleansers, soaps, sunscreen, body wash, shaving cream |
| `skin_lightening` | Skin lightening, bleaching or fade creams |
| `supplement_or_drug` | Pills, gummies, supplements, and drugs such as minoxidil |
| `talc_powder` | Baby or body powders of the kind historically made with talc |
| `tattoo_henna` | Tattoo inks, permanent makeup pigments, black henna, microblading |
| `unclassified` | Not one of the 17 categories: not enough information, or none of them fit |
