# Mistake found: voting-credits example arithmetic, White Paper 2.6 section 7.4

I am an Early Birds participant. #AssetrixEarlyBirds

White Paper 2.6 section 7.4 gives a voting-credits example: the pool holds 100 tokens with backing of $300, that is $3 per token. Participant A closes a position with collateral of $5, participant B closes a position with collateral of $15, each position one token. The table says A gives $1.98 to others and B gives $11.86 to others. A's figure is right: new backing 305/101 = $3.0198, given to others 100 x 0.0198 = $1.98. B's figure is wrong: new backing 315/101 = $3.1188, given to others 100 x 0.1188 = $11.88, not $11.86. The $11.86 figure appears twice in the table, in the given-to-others and price-of-one-vote columns. The error is small and the conclusion still holds, since 11.88/1.98 is exactly six times, but the printed number is not the correct arithmetic.

Source document: https://assetrix.org/documents/Assetrix_DAO_White_Paper_2_6_EN.docx
