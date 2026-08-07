Online-voting-system-in-python-
The Online Voting System is a Python application that allows users to cast votes for their preferred candidate using a unique voter ID. It prevents duplicate voting, records votes securely, displays the final vote count, and announces the winner. This project demonstrates the use of dictionaries, lists, loops, conditional statements.



# Online Voting System


CODE:-
candidates = {
    "1": "Alice",
    "2": "Bob",
    "3": "Charlie"
}

votes = {
    "Alice": 0,
    "Bob": 0,
    "Charlie": 0
}

voted_voters = []

print("===== ONLINE VOTING SYSTEM =====")

while True:
    voter_id = input("\nEnter Voter ID (or type 'exit' to finish): ")

    if voter_id.lower() == "exit":
        break

    if voter_id in voted_voters:
        print("You have already voted!")
        continue

    print("\nCandidates:")
    for key, value in candidates.items():
        print(f"{key}. {value}")

    choice = input("Enter your choice (1-3): ")

    if choice in candidates:
        candidate = candidates[choice]
        votes[candidate] += 1
        voted_voters.append(voter_id)
        print("Vote cast successfully!")
    else:
        print("Invalid choice!")

print("\n===== VOTING RESULTS =====")
for candidate, count in votes.items():
    print(f"{candidate}: {count} vote(s)")

winner = max(votes, key=votes.get)
print(f"\nWinner: {winner}")


sample input:-
===== ONLINE VOTING SYSTEM =====

Enter Voter ID (or type 'exit' to finish): 101

Candidates:
1. Alice
2. Bob
3. Charlie
Enter your choice (1-3): 2

Enter Voter ID (or type 'exit' to finish): 102

Candidates:
1. Alice
2. Bob
3. Charlie
Enter your choice (1-3): 1

Enter Voter ID (or type 'exit' to finish): exit


sample output:-
Vote cast successfully!
Vote cast successfully!

===== VOTING RESULTS =====
Alice: 1 vote(s)
Bob: 1 vote(s)
Charlie: 0 vote(s)

Winner: Alice


FEATURES:-
*User-friendly command-line interface.
*Multiple candidates.
*Prevents duplicate voting using Voter ID.
*Displays vote count for each candidate.
*Announces the winner.
*Beginner-friendly and easy to understan
