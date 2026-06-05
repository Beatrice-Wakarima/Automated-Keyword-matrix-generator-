# Business Scenario & Brief
A massive, value-focused online furniture retailer required a prototype search campaign configuration for their Sofas & Seating department.

## The Strategy & Constraints:

- The Catalog: Target 5 specific product types: sofas, convertible sofas, love seats, recliners, and sofa beds.

- Audience Profile: Highly price-sensitive, promotion-driven, and discount-seeking consumers.

- Budget Limits: A strict monthly budget ceiling meant zero tolerance for luxury/premium traffic (e.g., searches for "designer velvet couches") and a requirement to strictly avoid wasteful Broad Match keywords.

- The Task: Build a script that programmatically pairs product terms with value-intent modifiers, expanding them into a structured account hierarchy utilizing only Exact and Phrase match types.

## Tech Stack & Methods
Language: Python 3.x

Data Manipulation: pandas

PPC Mechanics: Combinatorial Keyword Expansion, Ad Group Clustering, Match Type Duplication.

 How It Works
- The script operates on a multi-step data pipeline to ensure structural integrity and strict adherence to the client's brief:

- Permutation Generation: Loops through products and value modifiers, creating bidirectional search terms ([Modifier] + [Product] and [Product] + [Modifier]) to capture all variations of user search behavior.

- Ad Group Assignment: Programmatically maps each keyword string to a specific, unique Ad Group based on the core product (e.g., AG_convertible sofas). This guarantees high Ad Relevance and optimized Quality Scores.

- Match-Type Matrix Multiplying: Duplicates the entire generated keyword database, assigning half to Exact match and half to Phrase match.

- Data Aggregation & Sorting: Concatenates the matrix and performs an alphabetical sort by Ad Group and Keyword to ensure flawless bulk importing.