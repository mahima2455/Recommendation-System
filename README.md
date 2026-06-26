print("Movie Recommendation System")

genre = input("Enter your favorite genre (action/comedy/horror): ").lower()

if genre == "action":
    print("Recommended: John Wick, Avengers")
elif genre == "comedy":
    print("Recommended: 3 Idiots, rajini murugan")
elif genre == "horror":
    print("Recommended: The Conjuring, Annabelle")
else:
    print("Sorry! No recommendation available.")
