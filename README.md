import random
WORDS = ["python", "laptop", "college", "program", "hangman"]  # 5 predefined words
MAX_WRONG_GUESSES = 6


def choose_word():
    return random.choice(WORDS)

def get_display_word(secret_word, guessed_letters):
    display = []
    for ch in secret_word:
        if ch in guessed_letters:
            display.append(ch)
        else:
            display.append("_")
    return " ".join(display)

def hangman():
    secret_word = choose_word()
    guessed_letters = set()
    wrong_guesses = 0

    print("Welcome to Hangman!")
    print("I have chosen a word. Try to guess it, one letter at a time.")
    print(f"You are allowed {MAX_WRONG_GUESSES} incorrect guesses.\n")

    # main game loop
    while True:
        print("Word:", get_display_word(secret_word, guessed_letters))
        print("Wrong guesses:", wrong_guesses)
        print("Guessed letters:", " ".join(sorted(guessed_letters)) if guessed_letters else "None")

        guess = input("Enter a letter: ").lower().strip()

        # validate input
        if len(guess) != 1 or not guess.isalpha():
            print("Please enter a single alphabet letter.\n")
            continue

        if guess in guessed_letters:
            print("You already guessed that letter. Try another one.\n")
            continue

        guessed_letters.add(guess)

        if guess in secret_word:
            print("Good guess!\n")
        else:
            wrong_guesses += 1
            print("Wrong guess!\n")

        # check win
        if all(ch in guessed_letters for ch in secret_word):
            print("Congratulations! You guessed the word:", secret_word)
            break

        # check lose
        if wrong_guesses >= MAX_WRONG_GUESSES:
            print("You ran out of guesses. The word was:", secret_word)
            print("Better luck next time!")
            break

if __name__ == "__main__":
    hangman()
