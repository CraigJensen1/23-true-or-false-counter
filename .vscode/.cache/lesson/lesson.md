# Lesson: 23: True or False Counter

Cheat concern: medium

## Estimated time

~30 minutes

## Goal

Write a C# program that counts how many values in a bool array are true.

## Concepts

Arrays, bool[], Length, looping through an array, and counting with a variable.

## Instructions (step by step)

Lesson: True or False Counter. The student writes a C# program that counts how many values in a bool array are true.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Arrays. New idea: an array holds several values of one type under one name. Show the example with prices. Positions start at 0, and Length says how many values there are. The student creates a bool array with at least five mixed values.
3. Looping. New idea for many students: a loop repeats code for each value. A for loop and a foreach loop are both fine. Show the one the student asks about. With for, the last position is Length minus 1.
4. Counting. The counter starts at 0 before the loop and goes up by one for each true value. A bool can go straight into the if, without == true.
5. Show the result. The output shows the count and how many values there are. The second number comes from Length, so it stays right when the array changes.
6. Test it. Have the student change the values, including an array with no true values at all, and check the count by hand.
7. Explain it. Ask the student, in their own words, how the counter changes while the loop runs.

Common mistakes: starting the counter inside the loop so it resets each time, <= Length which goes past the end, typing the total number of values as a fixed number, printing inside the loop, counting every value and not only the true ones.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Follow the counter by hand, value by value, and compare it with what the program shows. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Create the array**
   Student must show: A bool array holds at least five values, both true and false.
3. **Loop and count**
   Student must show: A loop goes through every value, and a counter that starts at 0 before the loop goes up only for true values.
4. **Show the count**
   Student must show: The output shows how many values are true and how many there are, and the second number comes from Length.
5. **Test other values**
   Student must show: The student changed the values in the array, including one with no true values, and the count was right each time.
6. **Explain it**
   Student must show: The student explains in their own words how the counter changes while the loop runs.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 25 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 20 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 15 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### An array of values

```csharp
decimal[] prices = { 2.50m, 4.00m, 1.25m };
Console.WriteLine(prices[0]);
Console.WriteLine(prices.Length);
```

### A for loop over an array

```csharp
string[] colors = { "red", "blue", "green" };
for (int i = 0; i < colors.Length; i++)
    Console.WriteLine(i + ": " + colors[i]);
```

### A foreach loop

```csharp
string[] rooms = { "Lab", "Gym", "Library" };
foreach (string room in rooms)
    Console.WriteLine(room);
```

### Adding one to a variable

```csharp
int visitors = 0;
visitors++;
visitors++;
Console.WriteLine(visitors);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
