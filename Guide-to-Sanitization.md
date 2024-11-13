# How to use the sanitization library
The main building block that we will be using all the time is `Predicate`. A [precidate](https://en.wikipedia.org/wiki/Predicate_(mathematical_logic)) is simply a generic function that takes in a value and returns a `boolean`.
We will use those predicates to enforce all the rules that the arguments **must** follow for the function to actually do its job and prevent hackers from abusing it.

To integrate the sanitization seamlessly and in the most intuitive way, we will now use `onSanitizedCall` rather than `onAuthenticatedCall`, the structure is very similar. Here is how to use it :
```typescript
export const myFunction = onSanitizedCall(Path.To.myFunction, {
    /* sanitization here, we define the predicates on all the fields of our arguments */
}, (userId, args) => {
    /* business logic here, as usual */
})
```

Let's imagine I want to enforce the following function arguments :
```typescript
interface FunctionArgs {
    name: string,
    age: number,
    gender: "m" | "f",
    nickname?: string,
    socialSecurityNumbers: number[]
}
```
Then we will use the following predicates :
```typescript
{
    name: Predicate.isString,
    age: Predicate.isPositive // This of course also checks if it is a number, it is contingent
    gender: Predicate.isIn(["m", "f"] as const),
    nickname: Predicate.isOptionalString,
    socialSecurityNumbers: [Predicate.isNonEmptyArray, Predicate.forEach(Predicate.isPositive)]
}
```
We have a perfect example of `Predicate` composition in this last field `socialSecurityNumbers` :
- **An array of predicates is itself a predicate**, and it returns true only if all of its predicates are satisfied.
- Since it is an array, we can use the predicate `forEach` which takes in another predicate, and all of the elements of that array must satisfy the given predicate.

This library also gives full type checking for Intellisense (you can't put a predicate `isNumber` on a `string` field for example) which prevents us from making silly mistakes.

**The case disjunction** is a very common pattern in our model, let's look at how to handle it :
```typescript
export interface MCQ {
    type: "MCQ",
    question: string,
    imageURL?: string,
    propositions: string[],
    answersIndices: number[],
    numberOfAnswers: number
}

interface TF {
    type: "TF",
    question: string,
    imageURL?: string,
    answer: boolean
}

type Exercise = MCQ | TF;

interface FunctionArgs {
    exercises: Exercise[]
}
```
We can see here that `Exercise` has a discriminant key `type` which can either take `MCQ` or `TF`, the sanitization of `FunctionArgs` would then be the following :
```typescript
exercises: Predicate.forEach(
    Predicate.dispatch("type", {
        MCQ: Predicate.fields({
            answersIndices: Predicate.forEach(Predicate.isNumber),
            imageURL: Predicate.isOptionalString,
            numberOfAnswers: Predicate.isStrictlyPositive,
            propositions: Predicate.forEach(Predicate.isString),
            question: Predicate.isString
        }),
        TF: Predicate.fields({
            answer: Predicate.isBoolean,
            question: Predicate.isString,
            imageURL: Predicate.isOptionalString
        })
    })
)
```

If you want to create custom predicates, such as `isValidExercise` for example, check `utils/custom-sanitizer` to see examples of how to do so cleanly.

Good luck and stay safe (with your functions)!