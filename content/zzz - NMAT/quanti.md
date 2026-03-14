# Order of Operations (PEMDAS)
The order of operations establish the **order** in which to use **operations**. The most commonly used mnemonic is PEMDAS, which stands for parentheses, exponents, multiplication and division, and addition and subtraction. There are two things of note:
1. "**Parentheses**" also includes brackets, sometimes used when parentheses are nested one set of parentheses are in another set, e.g. $-1\times[12\div(3+1)] = -1\times[12\div4] = -1\times3=-3$.
2. The rest of the operations come in pairs:
	- **Exponents** also includes "roots", which are the opposite variant of exponents. For example, $3^2=9$ ("3 raised to 2 is equal to 9") can be rearranged to $\sqrt{9}=3$—"the square (2nd) root of 9 is 3".
	- **Multiplication** and **division** are performed next, done from left to right.
		- $6\times4\div3=24\div3=9$
	- **Addition** and **subtraction** are the last operations to perform, also performed from left to right.

___

# Fractions
Fractions are a common method to represent a part of a whole and is written with a numerator (top number), a denominator (bottom number), and a fraction bar in between the numerator and denominator. The fraction bar represents division: $\frac{1}{2}$ is equivalent to $1\div2$. Visually, fractions are "parts of a whole".

![](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcS1iBh4b611vJwP22UFHbLL2s0TxMBhhzWHYA79F-JI6f-nzmDmvc_Bzik7t4tK9xZuxcwIN6HcnGO0V29CCZNmQr5a8I5K4344H8GUzNh-17inzh8)

## Types of Fractions and Conversion

| Type                     | Examples                                 | Description                                                                                                               |
| ------------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Proper Fractions**     | $\frac{2}{3}, \frac{4}{5}$               | The numerator (top number) is less than the denominator (bottom number). The value is always less than 1.                 |
| **Improper Fractions**   | $\frac{7}{6}, \frac{11}{9}$              | The numerator is greater than or equal to the denominator. The value is always 1 or greater than 1.                       |
| **Mixed Fractions**      | $3\frac{1}{4}, 5\frac{2}{3}$             | A combination of a whole number and a proper fraction. They are another way to write improper fractions.                  |
| **Unit Fractions**       | $\frac{1}{2}, \frac{1}{3}, \frac{1}{4}$  | A fraction where the numerator is always 1.                                                                               |
| **Like Fractions**       | $\frac{2}{7}, \frac{3}{7}, \frac{5}{7}$  | Fractions that share the exact same denominator. They can be added or subtracted directly.                                |
| **Unlike Fractions**     | $\frac{2}{3}, \frac{4}{5}, \frac{9}{50}$ | Fractions that have different denominators. They require finding a common denominator (LCM) before adding or subtracting. |
| **Equivalent Fractions** | $\frac{3}{4}, \frac{6}{8}, \frac{9}{12}$ | Fractions that look different but represent the same value. They can be simplified or scaled to equal one another.        |

These types are not always mutually exclusive; unit fractions are also proper fractions, like fractions can be proper, improper, or mixed, etc. There are some conversions, however, that may be necessary when solving problems involving fractions:
1. **Improper to Mixed**: Divide the numerator by the denominator, replace the numerator with the remainder, and "take out" the quotient as a whole number: $\frac{13}{5} \rightarrow 13 \div 5 = 2$ remainder 3 $\rightarrow 2\frac{3}{5}$.
2. **Mixed to Improper**: Multiply the whole number by the denominator then add it onto the numerator: $2\frac{3}{5} \rightarrow (2 \times 5) + 3 = 13 \rightarrow \frac{13}{5}$
3. **Equivalent**: multiply or divide both the numerator and denominator by a common factor. This may be useful to match fractions for performing addition and subtraction, and for simplifying fractions:
## Simplification
To simplify a fraction, first find the [[#Greatest Common Factor]] (GCF) of the numerator and denominator. This is the largest number that divides both terms evenly. A fraction is in its simplest form when the GCF is 1. Divide both the numerator and the divisor to reach the lowest terms.

### Greatest Common Factor

>[!TIP] A **factor** is an integer that a number is divisible by.
>A number, for example 24, will have factors 1, 2, 3, 4, 6, 12, and 24. This means that 24 is divisible by all of these numbers.
>- A number's factors will always include itself and 1.

"Greatest common factor" is the largest number by which two or more numbers are divisible by. This is useful for simplifying fractions—dividing the numerator and denominator of a fraction by their greatest common factor simplifies the fraction:

$$\frac{12}{18} = \frac{12 \div 6}{18 \div 6} = \frac{2}{3}$$

Finding the GCF of numbers can be done by identifying common factors. This can be done through prime factorization. This method just splits integers down by numbers they are divisible by repeatedly until you reach **prime numbers** (numbers that are no longer divisibly by factors other than 1 and itself).

$$\begin{array}{c} 60 \\ / \ \ \ \ \setminus \\ \mathbf{6} \ \ \ \ \ \ \mathbf{10} \\ / \ \setminus \ ~~~~ / \ \setminus \\ \mathbf{2} \ \ \mathbf{3} ~~~~\ \mathbf{2} \ \ \mathbf{5} \end{array}$$

### Least Common Multiple
The least common multiple is the smallest number which two numbers are factors of. Essentially, it is the first time two numbers will *meet* as they are multiplied. This is useful for "aligning" two fractions when performing operations between them. To illustrate, take 4 and 6—their multiples are:
- Multiples of 4: $4, 8, \mathbf{12}, 16, 20, \mathbf{24}, \ldots$
- Multiples of 6: $6, \mathbf{12}, 18, \mathbf{24}, 30, \ldots$
- The common multiples are 12, 24, and so on.
- The **Least Common Multiple (LCM)** is $\mathbf{12}$.

This can be used to "align" fractions by matching the fraction's denominator to the LCM of both fractions:

$$
\begin{array}{l}
\text{To add } \frac{1}{6} \text{ and } \frac{3}{10}, \text{ we must find the LCM of the denominators, 6 and 10.} \\ \\
\text{Prime Factorization:} \\
6 = 2 \times 3 \\
10 = 2 \times 5 \\
\text{LCM}(6, 10) = 2 \times 3 \times 5 = \mathbf{30} \\ \\

\text{Step 2: Align the fractions to the common denominator (LCM = 30):} \\
\frac{1}{6} = \frac{1 \times 5}{6 \times 5} = \frac{5}{30} \\
\frac{3}{10} = \frac{3 \times 3}{10 \times 3} = \frac{9}{30} \\ \\

\text{Step 3: Perform the addition and simplify:} \\
\frac{1}{6} + \frac{3}{10} = \frac{5}{30} + \frac{9}{30} \\
= \frac{14}{30} \\
= \frac{14 \div 2}{30 \div 2} = \mathbf{\frac{7}{15}}
\end{array}
$$

### The Ladder Method for GCF and LCM
When solving on paper, finding all factors may be too time consuming. A simpler method for finding common factors is to find numbers that both integers are divisible by until no further division can occur, and multiplying them:

$$
\begin{array}{r|rr}
\mathbf{2} & 30 & 42 \\
\hline
\mathbf{3} & 15 & 21 \\
\hline
& \mathbf{5} & \mathbf{7}
\end{array}
$$

The GCF is the product of the common factors on the left side:

$$\text{GCF}(30, 42) = 2 \times 3 = \mathbf{6}$$

This method is also used to find the LCM by multiplying *all* the numbers on the outside of the ladder. This includes the factors on the left and the final quotients at the bottom:

$$
\quad \text{LCM}(30, 42) = 2 \times 3 \times 5 \times 7 = \mathbf{210}
$$

>[!WARNING] Dealing with Monomials
>Because of the nature of monomials, the variables themselves are factors of the term. This means that something like $6x³y²$ is broken down into $\{2, 3, x, x, x, y, y\}$. To find the GCFs and LCMs of these terms, split the monomials into their coefficients and the variables. Use the example $4x^2y^5$ and $6x^4y^3$.
>1. GCF: Find the GCF of the coefficients as normal, then compare the powers of the variables, then combine:
>	- The GCF of 4 and 6 is 2.
>	- Find the ***lowest power*** for each variable: in this case, it's $x^2$ and $y^3$.
>	- Combine: $GCF(4x^2y^5, 6x^4y^3)=2x^2y^3$
>2. LCM: Find the LCM of the coefficients as normal, then compare the powers of the variables, then combine:
>	- The LCM of 4 and 6 is 12.
>	- Find the ***highest power*** for each variable: in this case, it's $x^4$ and $y^5$.
>	- Combine: $GCF(4x^2y^5, 6x^4y^3)=12x^4y^5$
>
>>[!WARNING]- Conceptual Justification
>>1. The GCF looks for a value that both $x^2$ and $x^4$ can be divided by. The **smallest** power will always be covered by the greater values.
>>	- $y^2 \div x^2=1$ and $x^4 \div x^2 = x^{(4-2)}=x^2$.
>>	- Don't think of this as normal division. This will still work for $y^3$ and $y^5$ because $y^3 \div y^3=1$ and $y^5 \div y^3 = y^{(5-3)} =y^2$. As long as the quotient is a term with a positive (or zero) exponent, it is considered a perfect division.
>>1. The LCM looks for a value that is divisible by both $x^2$ and $x^4$. **The LCM must include enough variables to cover the largest term.** Since $y^5$ is the largest term, using it guarantees that $y^3$ will divide into it perfectly, making $y^5$ the smallest possible common multiple.
>>	- $y^5 \div y^3 = y^{(5-3)} = y^2$ and $y^5 \div y^5=1$.

## Comparison
1. Fractions with the **same denominator** (Like Fractions): the smaller numerator is smaller, the larger numerator is larger. For example,
2. Fractions with the **same numerator**:
3. Fractions with **different denominators** (Unlike Fractions):
	- **Least Common Denominator (LCD) Method:** Using the **Least Common Multiple (LCM)** of the denominators to convert both fractions to equivalent forms, then comparing the numerators. For example, $\frac{15}{45}$ vs. $\frac{2}{9} \rightarrow$ $\frac{15}{45}\text{ vs. }\frac{10}{45}$. Since $15>10$, then $\frac{15}{45} > \frac{2}{9}$
	- **Cross-Multiplication Method:** Multiplying the numerator of one fraction by the denominator of the other. The side with the larger product corresponds to the larger fraction. For example, $\frac{2}{3}$ vs. $\frac{3}{5} \rightarrow 2 \times 5 = 10$ and $3 \times 3 = 9$. Since $10 > 9$, then $\frac{2}{3} > \frac{3}{5}$).

## Addition and Subtraction
1. **Like Denominators**: The denominator represents the size of the pieces; if the denominators of both fractions are the same, then the pieces are the same size, and therefore you can simply add or subtract the numerators, and keep the denominator the same. For example, $\frac{1}{2}+\frac{1}{2}=\frac{2}{2}$ and $\frac{2}{3}-\frac{1}{3}=\frac{1}{3}$.
2. **Unlike Denominators**: As previously discussed, unlike fractions must be first converted to be like fractions. To do this, multiply the fractions to match their [[#Least Common Multiple|LCM]]. For example, take $\frac{1}{2}+\frac{1}{3}$.
	- Find the LCM of 2 and 3, which is 6. The new denominators should be 6 so that operations can be performed directly on the fractions.
	- Divide the LCM by the current denominator, then multiply the numerator by that amount. For example, for $\frac{1}{2}$, $6\div2=3$ so the numerator (in this case 1) should be multiplied by 3, resulting in the equivalent fraction of $\frac{3}{6}$.
	- Do the same for the second fraction, $\frac{1}{3}$: $6\div3=2$ so the numerator (also 1) should be multiplied by 2, resulting in the equivalent fraction of $\frac{2}{6}$.
	- Then, since the two fractions are now like fractions, addition can be performed directly: $\frac{3}{6}+\frac{2}{6}=\frac{5}{6}$.
3. **Mixed Fractions**: There are two methods to add or subtract mixed fractions. Either convert it to its improper form and solve as described previously, or use the **slice method**. Treat the whole numbers separately from the fractions. For example:
		- $8\frac{4}{5}-6\frac{7}{10} \rightarrow 8+\frac{4}{5}-6+\frac{7}{10}$
		- Rearrange it to $(8-6)+(\frac{4}{5}-\frac{7}{10})$ and solve as usual:
		- $(2)+(\frac{8}{10}-\frac{7}{10})=(2)+(\frac{1}{10})=2\frac{1}{10}$

## Multiplication and Division
1. Two fractions can be multiplied by directly multiplying the numerators *and* the denominators: $\frac{2}{3}\times\frac{3}{5}=\frac{6}{15}=\frac{2}{5}$. However, this can be simplified by first performing a cancellation (see next section).
2. Division of fractions takes advantage of a property of **reciprocals** to convert a division operation into a multiplication operation: replace the second fraction with its reciprocal then multiply it with the first fraction.
	- Dividing by a fraction is the same as multiplying by its reciprocal. This works because you are effectively multiplying the original problem by a factor of 1: $\frac{a/b}{c/d} \times \frac{d/c}{d/c} = \frac{a}{b} \times \frac{d}{c}$.
	- If **mixed fractions** are used, [[#Types of Fractions and Conversion|convert]] them first to an improper form.

### Cross-Simplification Shortcut
A way to lessen the complexity of multiplication is **cross-simplification** or **cancellation**: Divide the numerator of fraction A and the denominator of fraction B with a common factor to simplify multiplication.

$$

\begin{array}{align}
\frac{4\over15} \times \frac{5}{8} \rightarrow \frac{\mathbf{4}\div 4}{15} \times \frac{5}{\mathbf{8}\div 4}\rightarrow\frac{1}{15}\times\frac{5}{2} \\
\frac{1}{15} \times \frac{5}{2} \rightarrow \frac{1}{\mathbf{15}\div5} \times \frac{\mathbf{5}\div5}{8}\rightarrow\frac{1}{3}\times\frac{1}{2}\\
\frac{1}{3}\times\frac{1}{2}=\boxed{\frac{1}{6}}
\end{array}

$$

>[!TIP] Regular simplification of either fraction is also fine, as simplified fractions are equivalent to the original fractions!

## Sample Word Questions
1. Three light bulbs flash at intervals of 5, 6, and 7 minutes respectively for light bulbs A, B, and C. If all lights flash at 10:00 AM, at what time will all light bulbs flash simultaneously again?

>[!SUCCESS]- Solution
>This problem requires finding the **least common multiple** of the three light bulbs. The LCM in this case is the length of time where all three light bulbs will have a flash at, i.e. a multiple of all three intervals. To be verbose, the times at which the light bulbs will flash are:
>1. **A**: 10:05, 10:10, 10:15, 10:20, 10:25, …
>2. **B**: 10:06, 10:12, 10:18, 10:24, 10:30, …
>3. **B**: 10:07, 10:14, 10:21, 10:28, 10:35, …
>
>To find the LCM, the ladder method can be used. Realize that the intervals 5, 6, and 7 are already prime, and therefore no longer divisible. This means all of these numbers are our factors: multiply them together to find the LCM, $5\times6\times7=\fbox{210 minutes}$.
>
>Add this to the initial time to get a final time of $\fbox{1:30 PM}$.

2. A tailor needs $3\frac{1}{4}$ yards of fabric to make one jacket. Given $19\frac{1}{2}$ yards, how many jackets can be made?

>[!SUCCESS]- Solution
>This is a simple division problem. Convert the mixed fractions into improper form, then divide as normal and simplify when possible:
>
>$$
>\begin{array}{align}
>19\frac{1}{2}\div3\frac{1}{4} \\
>= \frac{1+(19\times2)}{2}\div\frac{1+(3\times4)}{4} \\
>= \frac{39}{2}\div\frac{13}{4} \\
>= \frac{39}{2}\times\frac{4}{13} \\
>= \frac{3}{1}\times\frac{2}{1} \\
>=\frac{3\times2}{1\times1} \\
>=\frac{6}{1}=\fbox{6 jackets}
>\end{array}
>$$

# Percentages
1. **Percentages**, meaning "per centum", meaning "per 100", is also used to represent a part of a whole, similar to [[#Fractions|fractions]]. Percentages are fractions whose denominator is 100.
	- When interpreted, something like 40% is 40 "out of" 100, if 100 was something you were picking from. "40% of my 100 students are female" would mean that 40 students are female. Remember that "100%" is representative of the total, so the previous example applied to a class of 200 students would mean 80 of the students are female.
2. **Decimals**: A "decimal" is also a portion of a whole, represented by numbers to the right of the decimal point. The `.25` in `1.25` is the decimal part. $1\% = 0.01$, because 100 0.01s will make up one 1.
## Conversion Between Percentages, Decimals, and Fractions
1. **Percentage to decimals**: Percentages can be directly converted to decimals like so:
	- Move the decimal point (On the right for whole numbers. I've placed an extra zero to illustrate it better) two places to the left: $98.0\% = 0.98$
	- Percentages themselves can have decimals, and those simply extend farther to the right as decimals: $12.5\% = 0.125$.
	- Percentages can also *go over* 100%. This extends to the left: $225\% = 2.25$
2. **Decimals to percentage**: simply reverse the process; move to the left. $0.85=85\%,3.44=344\%$ and so on.
3. **Percentage to fractions**: As mentioned before, a percent is also one one-hundredth of a whole, which literally means it is $\frac{1}{100}$. For a percentage, simply use the percentage as a numerator for a fraction whose denominator is 100. 50% is $\frac{50}{100}$, 16.7% is $\frac{16.7}{100}$, and so on.
	- Don't forget to simplify fractions when possible. 50% can be simplified to $\frac{1}{2}$, 12.5% can be simplified to $\frac{1}{8}$, etc.
4. **Fractions to percentage**: To make a fraction represent a whole made up of 100 parts, multiply the fraction by 100 (remember that for whole numbers, the denominator is 1), then add a percent symbol.
	- $\frac{5}{8}\rightarrow\frac{5}{8}\times\frac{100}{1}\rightarrow\frac{5}{2}\times\frac{25}{1}=\frac{125}{2}=62.5\%$
	- $\frac{9}{25}\rightarrow\frac{9}{25}\times\frac{100}{1}\rightarrow\frac{9}{1}\times\frac{4}{1}=\frac{36}{1}=36\%$
5. **Decimals to fractions**: Set the decimal as the numerator and the denominator as 1. Move the decimal point to the right for both until no more decimals are present. I've added trailing zeroes to `1` to illustrate that there are always zeroes to the right of the number. Simplify decimals when possible.
	- $0.33 = \frac{0.33}{1.00}=\frac{3.3}{10.0}=\frac{33}{100}$
	- $0.825 = \frac{0.825}{1.000}=\frac{8.25}{10.00}=\frac{82.5}{100.0}=\frac{825}{1000}=\frac{33}{40}$
	- $2.4 = \frac{2.4}{1.0}=  \frac{24}{10} = \frac{12}{5}$
6. **Fractions to decimals**: Divide the numerator by the denominator. For mixed fractions, take out the whole number and combine it after:
	- $1\frac{3}{8}\rightarrow$ $1 + \frac{3}{8}$. Solve for $\frac{3}{8}$ via long division:

$$
\begin{array}{r}
0.375 \\[-3pt]
\mathbf{8} \hspace{0pt} \overline{\smash{)} 3.000} \\[-3pt]
\underline{-2.4} \downarrow \hspace{1pt} \\[-3pt]
60 \hspace{4pt} \\[-3pt]
\underline{-56} \downarrow \hspace{-4pt} \\[-3pt]
40 \hspace{-1pt}\\[-3pt]
\underline{-40} \hspace{-1pt}\\[-3pt]
0
\end{array}
$$

	- Then add 1 back in: $1+0.375 = 1.375$

## Problems with Percentages
There are generally three parts to problems with percentages:

$$\frac{\text{Part}}{\text{Whole}} = \frac{\text{Percent}}{100}$$

Problems may look for parts of a whole, what percentage a part is of a whole, or what the whole is given a percentage and what part it corresponds to:

|**Goal**|**Wording Clue**|**Example Wording**|
|---|---|---|
|**Find the Part**|"…what is **X% of**…"|"What is $10\%$ of $150$?"|
|**Find the Percent**|"**X is what percent of** Y?"|"The score of $45$ is what percent of $50$?"|
|**Find the Whole**|"**X is Y% of** what number?"|"$20$ is $40\%$ of what number?"|

>[!WARNING] Nested Problems
>These can also appear as nested problems, such as "80% of 360 is what percent of 720". Just tackle the problems one at a time to arrive at the final answer.

### Finding the Part
1. If the fraction is easily convertible to a simple fraction, do so:
	- What is 80% of 15?
		- Convert to fraction: $80\% = \frac{80}{100} = \frac{4}{5}$
		- Multiply with the whole: $\frac{4}{5}\times\frac{15}{1}$
		- Simplify: $\frac{4}{1}\times\frac{3}{1}=\frac{12}{1}=12$
2. Convert the fraction to decimal and solve via long multiplication:
	- What is 80% of 15?
		- Convert to decimal: 0.8
		- Multiply with the whole: $0.8\times15 \rightarrow 120 \rightarrow 12.0$
			- I just cut out the solution, but remove all the decimals and count how many places were moved ($0.8 \rightarrow 8$, so 1 place)
			- Add in the 1 place back after multiplying 8 and 15: ($120\rightarrow12.0)$
3. Using **benchmarks**—common percentages that can be directly applied to numbers via specific operations:

|**Percentage**|**Calculation Shortcut**|**Example for 400**|
|---|---|---|
|**10%**|Move the decimal one place left ($\div 10$).|$10\%$ of $400 = \mathbf{40}$|
|**1%**|Move the decimal two places left ($\div 100$).|$1\%$ of $400 = \mathbf{4}$|
|**50%**|Divide the number by 2 ($\div 2$).|$50\%$ of $400 = \mathbf{200}$|
|**25%**|Divide the number by 4 ($\div 4$).|$25\%$ of $400 = \mathbf{100}$|
|**5%**|Take half of the $10\%$ value ($\div 20$).|$5\%$ of $400$ is half of $40 = \mathbf{20}$|

4. The **commutativity shortcut** uses the property of $\frac{A}{100}\times\frac{B}{1}=\frac{B}{100}\times\frac{A}{1}$. Basically, $A\%$ of $B$ is the same as $B\%$ of $A$. This can be used when the whole being solved for would serve as a better percentage. For example:
	- Calculating $16\%$ of $25$ is hard. Calculating $25\%$ of $16$ is easy:
		- $25\%$ of $16 = 16 \div 4 = \mathbf{4}$
	- Calculating $4\%$ of $75$ is complex. Calculating $75\%$ of $4$ is easy:
		- $75\%$ of $4 = \frac{3}{4} \times 4 = \mathbf{3}$.

Common problems that require this type of operation include:

| **Wording Type**       | **Examples of Phrases**                                                                                       | **Mathematical Implication**                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Key Indicator**      | The Word "**Of**"                                                                                             | The word "**of**" almost always signifies **multiplication**: 20% of 5 is mathematically equivalent to $20\%\times5$ |
| **Direct Calculation** | "What is **X% of** Y?"<br>"Calculate **X% of** the total cost."                                               | $\frac{X}{100} \times Y$                                                                                             |
| **Discount/Reduction** | "Find the total amount **after a Z% discount**."<br>"What is the **sale price** if it's Z% off?"              | $Y \times (1 - \frac{Z}{100})$                                                                                       |
| **Increase/Markup**    | "What is the total **after a Z% increase**?"<br>"Find the final price with a **Z% tax**."                     | $Y \times (1 + \frac{Z}{100})$                                                                                       |
| **Part-to-Whole**      | "**X% of** the students passed the test."<br>"How many units represent **X percent** of the total inventory?" | Solving for the specific number that represents that percentage of the whole.                                        |

### Finding the Percent
Finding the percent means identifying what percentage a part is of a whole. For example, 5 is 10% of 50. The question would be posed as, "5 is what percent of 50?". This can be solved by framing the part and whole as a fraction, and converting the fraction into a percentage. Refer to the previous section for [[#Conversion Between Percentages, Decimals, and Fractions|conversion]].
1. 5 is what percent of 50?
	- $\frac{5}{50}\times\frac{100}{1}=\frac{5}{2}\times\frac{4}{1}=\frac{20}{2}=\frac{10}{1}=10\%$
2. 48 is what percent of 80?
	- $\frac{48}{80}\times\frac{100}{1}=\frac{48}{4}\times\frac{5}{1}=\frac{240}{4}=\frac{60}{1}=60\%$

Other shortcuts:

| **Type**                 | **Best For**                                                            | **Process**                                                                                               |
| ------------------------ | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **$10\%$ Chunking**      | Finding percentages that are multiples of 5 (e.g., $15\%, 35\%, 95\%$). | Calculate $10\%$ and add/subtract the remaining $5\%$ chunk.                                              |
| **$1\%$ Multiplier**     | When the whole number is large and ends in zeros (e.g., $700, 1200$).   | Find $1\%$ and see how many times it fits into the Part.                                                  |

### Finding the Whole
Finding the whole is basically $\text{Part}\over\text{Percent (as decimal)}$ as an algebraic rearrangement of $\text{Part}=\text{Whole}\times\text{{Percent}}$. A simple way to perform this is to frame the percent as a fraction and divide the part with it. This also allows for simplification in order to arrive at an answer quicker:
1. Find the Whole when 30 is 25% of the Whole
	- Convert percent to fraction and simplify: $25\% = \frac{25}{100} = \frac{1}{4}$
	- Convert to multiplication: $\frac{30}{1}\div\frac{1}{4}=\frac{30}{1}\times\frac{4}{1}=\frac{120}{1}=120$
2. Find the Whole when 15 is 60% of the Whole
	- Convert percent to fraction: $60\% = \frac{60}{100} = \frac{3}{5}$
	- Convert to multiplication: $\frac{15}{1}\div\frac{3}{5}=\frac{15}{1}\times\frac{5}{3}=\frac{5}{1}\times\frac{5}{1}=\frac{25}{1}=25$

Other shortcuts:

| **Shortcut Type**                        | **Best For**                                                                          | **Process**                                                                                                                                                                                                                                                                                                        |
| ---------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **$1\%$ Multiplier**                     | Percentages that are small or awkward ($\mathbf{4\%}, \mathbf{13\%}, \mathbf{21\%}$). | **Divide** the **Part** by the numerical value of the percent (to find the value of $1\%$ of the Whole). Then, **multiply** that result by $100$ (to find $100\%$).<br><br>$52$ is $4\%$ of?<br>→ $52\div4=13$, therefore, 1% = 13.<br>→ $13\times100=1300$                                                        |
| Decimal Shifting (When solving on paper) | Complex decimals (e.g., $1.5\%, 12.5\%$).                                             | **Shift** the decimal in the percentage rate until it is a whole number. **Shift** the decimal in the **Part** by the *same number of places*. Then, perform the simplified whole number division.<br><br>$9$ is $1.5\%$ of?<br>→ $\frac{9}{0.015} = \frac{9000}{15}$<br>→ $\frac{9000}{15} = \frac{600}{1} = 600$ |

# Proportion

>[!TIP] Ratios
>A **ratio** is simply a comparison of two quantities, often expressed by division. It tells us the relative size of one value compared to another. They show "for every $A$, there are $B$." This can be expressed as $\frac{A}{B}$, $A:B$, or "$A$ to $B$". For example:
>1. "For every class, there are 50 students"
>	- $\frac{1\text{ class}}{50\text{ students}}$ or $1\text{ class}:50\text{ students}$
>2. "A library has 20 fiction books and 40 non-fiction books. What is the ratio of fiction to non-fiction books?"
>	- This question basically asks, "how many fiction books are there per non-fiction book?"
>	- Plugging in the givens, the ratio is $20\text{ fiction books}:40\text{ non-fiction books}$.
>	- Simplifying the ratio, as it is also just a fraction, can show us that there is 1 fiction book for every 2 non-fiction books (1:2).
>	- The first mentioned variable (i.e., "fiction") is $A$ in $A:B$. The second, (i.e., non-fiction), is $B$.

A proportion equates two **ratios**. It can be expressed as:
1. $A$ to B is equal to $C$ to $D$.
2. $A$ is to $B$ as $C$ is to $D$
3. $A:B=C:D$ or $A:B::C:D$ (most common)
4. $A/B$ = $C/D$

Essentially, it connects two numerical relationships to each other—makes them balanced. This gives it some unique properties. First, know that the terms of a proportion have specific names and relationships:
- **Extremes:** The outer terms ($A$ and $D$).
- **Means:** The inner terms ($B$ and $C$).

Knowing these terms allow for the demonstration of the most fundamental property of proportions:

$$\text{If } \frac{A}{B} = \frac{C}{D}, \text{ then } \mathbf{A \times D = B \times C}$$

## Solving Problems with Proportions
Basically, **the product of the extremes must equal the product of the means**. This is useful when the question involves finding a missing value value in a proportion. Take an example: A recipe for 4 servings of pancakes requires 2 cups of batter. We can establish the following: $2\text{ cups of batter}:4\text{ pancakes}$. If someone needed to make enough pancakes for 12 people, they would have to?
1. **Standard Method** (Cross Multiplication)
	- Write the proportion: $2\text{ cups of batter}:4\text{ pancakes}::\mathbf{x}\text{ cups of batter}:12\text{ pancakes}$
	- Use the fundamental property: $2\times12=4\times\mathbf{x} \rightarrow 24=4x$
		- $\frac{4x}{4}=\frac{24}{4} \rightarrow x=6$
	- Therefore, it would take 6 cups of batter to make 12 pancakes.
2. **Scaling Factor**: Intuitively, the relationship between $A$ and $C$ must be the same relationship between $B$ and $D$. The scaling factor can be applied to the missing value.
	- $12\text{ servings}\div4\text{ servings}=3$ (the scaling factor)
	- $2\text{ cups of batter}\times3=6\text{ cups of batter}$
3. **Unit Rate**: Find the batter required *per serving*, then multiply it by the needed amount of servings.
	- 2 cups of batter ÷ 4 servings = 0.5 cups of batter/serving
	- 0.5 cups of batter/serving × 12 servings = 6 cups of batter

| Type of Problem        | Real-World Scenario                                                                     | Key Wording Clues                                                                    | General Proportional Setup                                                                                  |
| ---------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| **Scaling**            | Recipes, paint mixtures, or ingredient ratios.                                          | "If $A$ requires $B$, how much $B$ is needed for $C$?" or "Maintain the same ratio." | $\frac{\text{Component 1}}{\text{Component 2}} = \frac{\text{New C1}}{\text{New C2}}$                       |
| **Unit Conversions**   | Currency exchange, distance unit conversion (miles to km), or time conversion.          | "If $X$ units equals $Y$ units, then $Z$ units equals what?"                         | $\frac{\text{Unit 1A}}{\text{Unit 2A}} = \frac{\text{Unit 1B}}{\text{Unit 2B}}$                             |
| **Rate & Distance**    | Calculating travel time or distance covered at a constant speed or rate of consumption. | "At the same speed/rate…" or "If $A$ miles takes $B$ minutes…"                       | $\frac{\text{Distance 1}}{\text{Time 1}} = \frac{\text{Distance 2}}{\text{Time 2}}$                         |
| **Percentages**        | Finding the Part, the Whole, or the Percent.                                            | "$A$ is $B\%$ of $C$." (All three variable scenarios).                               | $\frac{\text{Part}}{\text{Whole}} = \frac{\text{Percent}}{100}$                                             |
| **Similarity & Scale** | Geometry problems involving similar triangles, blueprints, or map scales.               | "Similar figures," "Scale factor," or "Ratio of height to shadow is constant."       | $\frac{\text{Side 1 (Small)}}{\text{Side 1 (Large)}} = \frac{\text{Side 2 (Small)}}{\text{Side 2 (Large)}}$ |
| **Financial Rates**    | Calculating taxes, sales commissions, or tips based on a percentage of a total bill.    | "The tax rate is $X\%$," or "Find the $Y\%$ tip on the bill."                        | $\frac{\text{Tax/Tip Amount}}{\text{Bill Total}} = \frac{\text{Rate}}{100}$                                 |

# Sequences and Series
Arithmetic and Geometric Sequences/Series are critical for modeling linear growth/decay (kinetics, titration) and exponential growth/decay (radioactive decay, half-life). These appear in areas outside of the quantitative section.

A **sequence** is an ordered list of numbers (terms) that follow a specific pattern or rule. Depending on the rule (or type of "growth") of the sequence, it may be classified as **arithmetic** (linear growth) or **geometric** (exponential growth/decay).

A **series** is the sum of the terms of a sequence. Like the two types of sequences, there are two types of series, depending on the sequence they summate.
## Arithmetic Sequences (Linear Growth)

In an arithmetic sequence, each term is found by **adding or subtracting** a constant value to the previous term. The **key formula** for finding the $n$-th term of an arithmetic sequence is $a_n = a_1 + (n-1)d$. Generally, this formula is used to calculate the value of a property (like concentration or temperature) after a fixed number of steps, assuming a constant rate of change. This formula works by simply multiplying the increase per term ($d$) with how many terms will pass ($n-1$) and adding that to the initial value ($a_1$).

| Term  | Definition                                                               |
| ----- | ------------------------------------------------------------------------ |
| $a_n$ | The $n$-th term (the value you are trying to find).                      |
| $a_1$ | The first term of the sequence.                                          |
| $n$   | The position of the term in the sequence (e.g., $n=5$ for the 5th term). |
| $d$   | The **Common Difference** (the constant value added).                    |

>[!EXAMPLE] Example
>Given the sequence: $5, 8, 11, 14, \ldots$, find the 8th term.
>- Find $d$ by subtracting a term from the next term: $8 - 5 = 3$. ($d=3$)
>- Find $a_8$ (the 8th term) by plugging in the known values into the formula: $a_1 = 5$, $n=8$, $d=3$.
>
>$$a_8 = 5 + (8-1)3 = 5 + (7)(3) = 5 + 21 = \mathbf{26}$$

## Geometric Sequences (Exponential Growth/Decay)

In a geometric sequence, each term is found by **multiplying** the previous term by a constant value. The **key formula** for finding the $n$-th term of a geometric sequence is $a_n = a_1 \cdot r^{n-1}$. This formula directly models radioactive decay (half-life), compound interest, and first-order reaction kinetics where the amount remaining increases or decreases by a constant *factor* over time. This formula works by simply multiplying the factor per term ($r$) with how many terms will pass ($n-1$) and adding that to the initial value ($a_1$).

|Term|Definition|
|---|---|
|$a_n$|The $n$-th term.|
|$a_1$|The first term.|
|$n$|The position of the term.|
|$r$|The **Common Ratio** (the constant value multiplied).|

>[!EXAMPLE] Example
A sample starts with $a_1 = 100 \text{g}$. The common ratio for decay is $r = 0.5$ (half-life). What is the mass after 5 half-life cycles (i.e., the 6th term, since $n=1$ is the start)?
>- Find $a_6$: $a_1 = 100$, $n=6$, $r=0.5$
>- $a_6 = 100 \cdot (0.5)^{6-1} = 100 \cdot (0.5)^5$
>- $a_6 = 100 \cdot 0.03125 = \mathbf{3.125 \text{ g}}$
>
>A starting amount is $a_1 = 2$. The sequence increases by a factor of 3 ($r=3$). What is the 5th term?
>- Find $a_5$: $a_1 = 2$, $n=5$, $r=3$.
>- $a_5 = 2 \cdot (3)^{5-1} = 2 \cdot 3^4$
>- $a_5 = 2 \cdot 81 = \mathbf{162}$

## Arithmetic Series
The key formula for the sum of $n$ terms of an arithmetic series is:

$$S_n = \frac{n}{2} (a_1 + a_n)$$

This formula works by taking advantage of the *symmetry* of a series. Notice that in the simple series of $\{1, 2, 3, 4, 5, 6\}$, 1 + 6 = 7, 2 + 5 = 7, and 3 + 4 = 7. The formula pairs up terms then multiplies their sum by the number of pairs in the sequence.

>[!EXAMPLE] Example
>A medical intern performs 8 blood draws on their first day of rotation. Due to increased confidence and efficiency, they manage to increase the number of blood draws by 3 each day thereafter. What is the total number of blood draws the intern performs during the first 15 days?
>- Determine the variables: $n=15$, $a_1=8$, $d=3$
>- Find the final term ($a_{15}$) using the key formula for sequences: $a_n=a_1+d(n-1)$
>	- $a_{15}=8+3(15-1)=8+3(14)=8+42=50$
>- Next, calculate the *total* number of blood draws in the first 15 days with the key formula for the arithmetic series: $S_n=\frac{n}{2}(a_1+a_n)$
>	- $S_{15}=\frac{15}{2}(8+50)=\frac{15}{2}(58)=15\cdot29=435$

## Geometric Series
The key formula for the sum of $n$ terms of a geometric series is:

$$S_n = \frac{a_1 (1 - r^n)}{1 - r}$$

>[!EXAMPLE] Example
>A student saves $10 in January. Each following month, they save 50% more than they did the previous month. What is the total amount of money they have saved after 6 months?
>- Determine the variables: $a_1 = 10$, $n = 6$ $r=150\%=1.5$ ("50% more")
>- $S_6= \frac{10(1-1.5^6)}{1 - 1.5}$
>- $S_6= \frac{10 (1 - 11.390625)}{-0.5}$
>- $S_6 = \frac{10 (-10.390625)}{-0.5}$
>- $S_6 = \frac{-103.90625}{-0.5}$
>- $S_6 = \mathbf{207.8125}$
>
>Note that this example is particularly complicated. In the NMAT, given there are no calculators allowed, these types of formulas will have easier-to-compute solutions.

### Infinite Geometric Series ($S_{\infty}$)
If the common ratio $r$ is between $-1$ and $1$ ($|r| < 1$), the sum of the infinite series converges to a finite value.

$$S_{\infty} = \frac{a_1}{1 - r}$$

>[!EXAMPLE] Example
>A basketball is dropped from a height of $12$ feet. After each bounce, it rebounds to $\frac{2}{3}$ of the height of the previous bounce. If the ball is allowed to bounce indefinitely, what is the total vertical distance it travels from the moment it is dropped?
>
>zzz

## Finding the Ratio/Difference from Two Non-Adjacent Terms
If given $a_x$ and $a_y$, you can quickly find $d$ or $r$ using the following:

| Type           | Method                                                                                                                 | Formula                                                        |
| -------------- | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Arithmetic** | The difference between $a_x$ and $a_y$ is the common difference, $d$, multiplied by the difference in their positions. | $d = \frac{a_y - a_x}{y - x}$                                  |
| **Geometric**  | The ratio of $a_y$ to $a_x$ is the common ratio, $r$, raised to the power of the difference in their positions.        | $r^{(y-x)} = \frac{a_y}{a_x}$$r = \sqrt[y-x]{\frac{a_y}{a_x}}$ |
