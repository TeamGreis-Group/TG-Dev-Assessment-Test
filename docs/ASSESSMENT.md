# TeamGreis Developer Assessment

**Version:** 1.0  
**Maximum score:** 100 points  
**Suggested duration:** 120 minutes  
**Level:** Mixed

## 1. Introduction

This assessment evaluates programming skills, technical understanding, problem-solving, software engineering practices and the ability to work with modern development workflows.

You may use the programming language you are most comfortable with for implementation tasks unless a task specifies otherwise.

Supported technologies include Swift, Python, JavaScript/TypeScript, C/C++, Java and PHP. SQL and Git/GitHub are assessed separately.

## 2. General rules

1. Complete the assessment independently.
2. Official programming documentation is permitted.
3. Disclose AI tools, code generators or external assistance if used. Be prepared to explain every submitted line and decision.
4. Write readable, maintainable code and handle errors deliberately.
5. Do not commit passwords, API keys, tokens or other secrets.
6. If you cannot complete a task, explain your approach and what remains.
7. Include tests for the practical implementation.

---

## SECTION A — Programming Logic

**15 points · Suggested time: 15 minutes**

### A1 — Array processing

Given:

`[4, 8, 2, 8, 10, 4, 6, 2]`

Write a function that:
1. Removes duplicate values.
2. Sorts the remaining values in ascending order.
3. Calculates the average of the resulting unique values.
4. Returns the smallest and largest values.

Explain the time complexity. Also describe how your function handles an empty input.

### A2 — Pair sum

Describe and implement an algorithm that determines whether at least two numbers in a list add up to a given target.

Example:
- Input: `[2, 7, 11, 15]`
- Target: `9`
- Expected result: `true`

Explain how your solution avoids unnecessary comparisons and state its expected time and space complexity.

---

## SECTION B — Practical Programming

**25 points · Suggested time: 35 minutes**

### B1 — User management module

Develop a small user management module. Each user must contain:

- Unique ID
- Username
- Email address
- Registration timestamp
- Active status

Implement:
1. Create a user.
2. Retrieve a user by ID.
3. Delete a user.
4. List all active users.
5. Prevent duplicate email addresses (case-insensitive comparison is expected).

Requirements:
- Use appropriate data structures.
- Validate user input.
- Handle errors explicitly.
- Keep the implementation modular.
- Include at least three meaningful tests, including a failure case.
- Explain any assumptions.

Use Swift, Python, JavaScript/TypeScript, C/C++, Java or PHP.

### B2 — Maintainability

Describe three implementation decisions that improve maintainability, reliability or testability.

---

## SECTION C — SQL and Databases

**10 points · Suggested time: 15 minutes**

Consider the following tables.

### users

| id | username | email | active |
|---:|---|---|---|
| 1 | Felix | felix@example.com | TRUE |
| 2 | Alex | alex@example.com | FALSE |
| 3 | Sam | sam@example.com | TRUE |

### projects

| id | name | owner_id |
|---:|---|---:|
| 1 | Aetheris | 1 |
| 2 | Mosaic | 1 |
| 3 | Calculator | 3 |

### C1 — Active users

Write a query that returns all active users.

### C2 — Project owners

Write a query that returns all projects together with their owner's username.

### C3 — Database concepts

Explain the purpose of:
- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- INDEX

Mention one trade-off or limitation of indexes.

---

## SECTION D — Debugging

**15 points · Suggested time: 15 minutes**

Analyze this Python code:

```python
def get_average(numbers):
    total = 0

    for number in numbers:
        total += number

    return total / len(numbers)


print(get_average([]))
```

Tasks:
1. Identify the problem.
2. Explain why it occurs.
3. Provide a corrected implementation.
4. Describe tests for normal input, empty input and invalid input.
5. Explain what happens if the input contains strings instead of numbers.

You may provide the corrected implementation in Python even if you selected another language for Section B.

---

## SECTION E — Architecture and Security

**15 points · Suggested time: 20 minutes**

### E1 — Architecture

TeamGreis wants to build a project management platform supporting:
- User accounts
- Authentication
- Projects and tasks
- Role-based permissions
- A REST API
- Database persistence

Describe a suitable architecture. Cover:
1. Frontend
2. Backend
3. Database
4. API communication
5. Authentication
6. Authorization
7. Error handling

A simple diagram is welcome. Explain at least two technical decisions and their trade-offs.

### E2 — Security

Answer:
1. Why should API keys never be committed to public repositories?
2. What is SQL injection and how can it be prevented?
3. How should passwords be stored?
4. Why is input validation important?
5. What does the principle of least privilege mean?

---

## SECTION F — Git and GitHub

**15 points · Suggested time: 15 minutes**

Use the repository or candidate-specific repository provided by the recruitment team.

Complete this workflow:
1. Clone the repository or create a fork.
2. Create a feature branch.
3. Implement a small, clearly described improvement.
4. Commit your changes using a meaningful commit message.
5. Push your branch.
6. Open a Pull Request.
7. Describe the changes and how you tested them.

Your Pull Request must contain:
- Descriptive title
- Summary of changes
- Implemented improvements
- Testing information
- Known limitations, if any

Suggested branch name: `feature/user-validation`

Suggested commit: `feat: add email validation to user module`

See [SUBMISSION.md](SUBMISSION.md) for the complete workflow.

---

## SECTION G — Technical Communication

**5 points · Suggested time: 5 minutes**

Answer briefly:
1. How do you approach a problem you have never encountered before?
2. How do you handle code written by another developer?
3. What do you do when you disagree with an architectural decision?
4. How do you ensure your code is reliable?
5. What would you like to improve as a developer?

---

## Submission checklist

- [ ] Practical implementation included
- [ ] Tests included and instructions provided
- [ ] SQL tasks answered
- [ ] Debugging task answered
- [ ] Architecture and security answers provided
- [ ] Pull Request created
- [ ] Code and decisions documented
- [ ] AI or external assistance disclosed, if applicable
- [ ] No secrets or personal data committed

**End of assessment. Thank you for your interest in TeamGreis.**