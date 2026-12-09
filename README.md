# 2.6-Dictionaries-Sets
1. Create playlist_durations and Look Up One Playlist
Dictionaries store key: value pairs, and you can look up a value by passing its key inside square brackets:

Python
playlist_durations = {
    "Lo-Fi Chill": 95,
    "Workout Beats": 64,
    "Indie Acoustic": 112,
    "Late Night Drive": 88,
    "Focus Instrumentals": 140,
}

print("Workout Beats duration (minutes):", playlist_durations["Workout Beats"])
2. Add a New Playlist and Update an Existing Duration
Assigning a new key adds a pair; assigning to an existing key updates its value in place:

Python
# Add a new playlist
playlist_durations["Road Trip Hits"] = 150

# Update an existing playlist's duration
playlist_durations["Lo-Fi Chill"] = 105

print(playlist_durations)
3. Delete a Playlist Using del
Use del dict[key] to remove a key-value pair from the dictionary (note that del raises a KeyError if the key is not present):

Python
del playlist_durations["Focus Instrumentals"]

print(playlist_durations)
4. Find Intersection and Union of Two Zomato Order Sets
Sets store unique unordered elements and support & (or .intersection()) for shared items and | (or .union()) for all unique items across both sets:

Python
last_week_orders = {"Biryani", "Butter Chicken", "Garlic Naan", "Gulab Jamun"}
this_week_orders = {"Paneer Tikka", "Biryani", "Garlic Naan", "Cold Coffee"}

both_weeks = last_week_orders & this_week_orders       # or .intersection()
all_unique_items = last_week_orders | this_week_orders # or .union()

print("Ordered in both weeks:", both_weeks)
print("All unique items across both weeks:", all_unique_items)
5. Filter insta_followers for Accounts with More Than 10,000 Followers
Use .items() to loop over (username, count) pairs and print usernames where count > 10000:

Python
insta_followers = {
    "daily.data.notes": 14200,
    "rohan_creates": 4850,
    "campus.frames": 23900,
    "minimal.desk.setup": 9950,
    "streetfood.trail": 61200,
}

for username, count in insta_followers.items():
    if count > 10000:
        print(f"{username}: {count} followers")

        1. How Dictionaries and Sets Work Under the Hood
Both Python dict and set are built on hash tables, giving them average O(1) time complexity for lookup, insertion, and deletion:

Hashing (hash(obj)): When you store or look up a key or element, Python calls hash(key) to compute an integer hash value. Only hashable objects (immutable objects whose hash never changes during their lifetime, and whose __eq__ matches __hash__) can be dict keys or set elements.

Index mapping and collision handling: Python uses part of the hash integer to pick a slot in an internal array. Because two distinct keys can map to the same slot (hash collision), Python uses open addressing with probing and checks equality (==) to confirm an exact match.

Compact dict layout & insertion order: Modern Python dictionaries store a sparse index table pointing into a dense entries array of (hash, key, value) records. This saves memory and preserves insertion order (and set uses a similar hash-table structure storing unique keys without values).

Resizing: As more entries are added, the table grows when occupancy crosses a load threshold, reallocating slots and rehashing existing entries so lookups stay fast.

2. Safe Key Lookup with .get()
Direct indexing (d[key]) raises a KeyError if key is missing. d.get(key, default) safely returns None (or your custom default) without raising an error and without inserting the key into d:

Python
playlist_durations = {"Lo-Fi Chill": 95, "Workout Beats": 64}

# Returns None instead of raising KeyError
print(playlist_durations.get("Focus Instrumentals"))

# Returns a custom fallback value (0) when missing
print(playlist_durations.get("Focus Instrumentals", 0))
(Note: Unlike .get(), .setdefault(key, default) does insert key: default into the dictionary if key is absent.)

3. Set Operations: Difference, Symmetric Difference, and More
Given two sets A and B:

Difference (A - B or A.difference(B)): Elements in A that are not in B (order matters: B - A can differ).

Symmetric difference (A ^ B or A.symmetric_difference(B)): Elements in either A or B, excluding elements present in both ((A - B) | (B - A)).

Union (A | B or A.union(B)): All unique elements across A and B.

Intersection (A & B or A.intersection(B)): Elements present in both A and B.

Python
last_week = {"Biryani", "Butter Chicken", "Naan"}
this_week = {"Naan", "Paneer Tikka", "Cold Coffee"}

print("Only last week (difference):", last_week - this_week)
# {'Biryani', 'Butter Chicken'}

print("In one week but not both (symmetric difference):", last_week ^ this_week)
# {'Biryani', 'Butter Chicken', 'Paneer Tikka', 'Cold Coffee'}

Here is a Python function that counts item frequencies using dict.get() and compares two collections using set operations (&, |, -, ^):

Python
def count_frequencies(items):
    """Return a dictionary mapping each item in `items` to its count using dict.get()."""
    counts = {}
    for item in items:
        counts[item] = counts.get(item, 0) + 1
    return counts


def analyze_collections(collection_a, collection_b):
    """Count item frequencies for each collection and compare them with set operations."""
    freq_a = count_frequencies(collection_a)
    freq_b = count_frequencies(collection_b)

    set_a = set(collection_a)
    set_b = set(collection_b)

    comparison = {
        "in_both": set_a & set_b,          # Intersection
        "all_unique": set_a | set_b,       # Union
        "only_in_a": set_a - set_b,        # Difference (A - B)
        "only_in_b": set_b - set_a,        # Difference (B - A)
        "in_one_not_both": set_a ^ set_b,  # Symmetric difference
    }

    return freq_a, freq_b, comparison


# Example usage: Zomato orders across two weeks
week_1 = ["Biryani", "Naan", "Biryani", "Paneer Tikka", "Naan"]
week_2 = ["Biryani", "Dal Makhani", "Naan", "Gulab Jamun"]

freq_1, freq_2, diff_summary = analyze_collections(week_1, week_2)

print("Week 1 frequencies:", freq_1)
print("Week 2 frequencies:", freq_2)
print("In both weeks:", diff_summary["in_both"])
print("Only in week 1:", diff_summary["only_in_a"])
print("Only in week 2:", diff_summary["only_in_b"])
print("In one week, not both:", diff_summary["in_one_not_both"])
print("All unique items:", diff_summary["all_unique"])
How It Works
dict.get(item, 0) + 1: Looks up item in counts; if it is not there yet, returns 0 instead of raising a KeyError, then adds 1.

Set conversions (set(...)): Normalizes lists or other iterables into unique sets so you can compare membership cleanly:

set_a & set_b finds items present in both collections.

set_a - set_b finds items unique to the first collection.

set_a ^ set_b finds items that appear in only one of the two collections.
