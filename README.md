**Link**-https://colab.research.google.com/drive/1YOMYk_jInSIdQh8tFSg6pAErzO3Pjd2f?usp=sharing
**1. Data Structures**
Dictionary of Lists (dict & list): Stores survey columns (S No / S_No, Name, Feedback, Rating) as dictionary keys mapped to lists of values, and appends new records to each list.
Set (set): Extracts unique words across all feedback entries while eliminating duplicates.

**2. User Input & Type Casting**
input(): Collects the number of new feedbacks to add, along with each entry's name, written feedback, and rating.

int(): Converts string inputs for the feedback count and numeric ratings (1–5) into integers.

**3. Loops & Conditionals**
for Loops & range(): Repeats input collection for the requested number of new feedbacks, iterates over feedback strings during cleaning and word counting, and loops through punctuation characters.

Conditionals (if) & Membership (in): Checks whether a target word appears within a feedback entry (case-insensitively).

**4. String Manipulation & Cleaning**
.lower(): Normalizes text to lowercase for uniform cleaning and case-insensitive word matching.

.replace(): Removes punctuation marks (such as ., ,, !, ?).

.split() & ' '.join(): Collapses multiple spaces and strips leading/trailing whitespace by splitting on whitespace and joining back with a single space, while also splitting text into individual words for word-level checks and word counts.

**5. User-Defined Functions**
def & return: Defines count_word_in_feedbacks(word) to take a search word as input and return how many feedbacks contain it (tested with "good", "poor", and "excellent").

**6. Aggregation, Pairing & Sorting**
sum() & len(): Computes the average rating across all feedbacks and determines auto-incremented serial numbers (S_No) starting from 11.

max() with a key function: Identifies the feedback entry with the highest word count.

zip() & sorted() (Optional Step): Pairs parallel lists (S_No, Name, Feedback, Rating) together and sorts records from highest to lowest rating (reverse=True).
