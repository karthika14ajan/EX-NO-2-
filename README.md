## EX. NO:2 IMPLEMENTATION OF PLAYFAIR CIPHER

 

## AIM:
 

 

To write a C program to implement the Playfair Substitution technique.

## DESCRIPTION:

The Playfair cipher starts with creating a key table. The key table is a 5×5 grid of letters that will act as the key for encrypting your plaintext. Each of the 25 letters must be unique and one letter of the alphabet is omitted from the table (as there are 25 spots and 26 letters in the alphabet).

To encrypt a message, one would break the message into digrams (groups of 2 letters) such that, for example, "HelloWorld" becomes "HE LL OW OR LD", and map them out on the key table. The two letters of the diagram are considered as the opposite corners of a rectangle in the key table. Note the relative position of the corners of this rectangle. Then apply the following 4 rules, in order, to each pair of letters in the plaintext:
1.	If both letters are the same (or only one letter is left), add an "X" after the first letter
2.	If the letters appear on the same row of your table, replace them with the letters to their immediate right respectively
3.	If the letters appear on the same column of your table, replace them with the letters immediately below respectively
4.	If the letters are not on the same row or column, replace them with the letters on the same row respectively but at the other pair of corners of the rectangle defined by the original pair.
## EXAMPLE:
![image](https://github.com/Hemamanigandan/EX-NO-2-/assets/149653568/e6858d4f-b122-42ba-acdb-db18ec2e9675)

 

## ALGORITHM:

STEP-1: Read the plain text from the user.
STEP-2: Read the keyword from the user.
STEP-3: Arrange the keyword without duplicates in a 5*5 matrix in the row order and fill the remaining cells with missed out letters in alphabetical order. Note that ‘i’ and ‘j’ takes the same cell.
STEP-4: Group the plain text in pairs and match the corresponding corner letters by forming a rectangular grid.
STEP-5: Display the obtained cipher text.




Program:

    #include <stdio.h>
    #include <string.h>
    #include <ctype.h>

    int main()
    {
    char plain[100], key[30], cipher[100], decrypted[100];
    char matrix[5][5], used[26] = {0};
    char a, b;
    int i, j, k, length;
    int r1, c1, r2, c2;

    printf("Enter the plain text: ");
    scanf("%99s", plain);

    printf("Enter the key: ");
    scanf("%29s", key);

    k = 0;

    for (i = 0; key[i] != '\0'; i++)
    {
        a = toupper(key[i]);

        if (a == 'J')
            a = 'I';

        if (a >= 'A' && a <= 'Z' && !used[a - 'A'])
        {
            matrix[k / 5][k % 5] = a;
            used[a - 'A'] = 1;
            k++;
        }
    }

    for (i = 0; i < 26; i++)
    {
        if (i != 9 && !used[i])
        {
            matrix[k / 5][k % 5] = 'A' + i;
            k++;
        }
    }

    printf("\nPLAYFAIR MATRIX:\n");

    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
            printf("%c ", matrix[i][j]);

        printf("\n");
    }

    length = 0;
    i = 0;

    while (plain[i] != '\0')
    {
        a = toupper(plain[i]);

        if (a == 'J')
            a = 'I';

        if (plain[i + 1] == '\0')
        {
            b = (a == 'X') ? 'Q' : 'X';
            i++;
        }
        else if (a == toupper(plain[i + 1]))
        {
            b = (a == 'X') ? 'Q' : 'X';
            i++;
        }
        else
        {
            b = toupper(plain[i + 1]);

            if (b == 'J')
                b = 'I';

            i += 2;
        }

        cipher[length++] = a;
        cipher[length++] = b;
    }

    cipher[length] = '\0';

    printf("\nPLAIN TEXT: %s", plain);
    printf("\nGROUPED TEXT: %s", cipher);

    for (i = 0; i < length; i += 2)
    {
        a = cipher[i];
        b = cipher[i + 1];

        for (j = 0; j < 5; j++)
        {
            for (k = 0; k < 5; k++)
            {
                if (matrix[j][k] == a)
                {
                    r1 = j;
                    c1 = k;
                }

                if (matrix[j][k] == b)
                {
                    r2 = j;
                    c2 = k;
                }
            }
        }

        if (r1 == r2)
        {
            cipher[i] = matrix[r1][(c1 + 1) % 5];
            cipher[i + 1] = matrix[r2][(c2 + 1) % 5];
        }
        else if (c1 == c2)
        {
            cipher[i] = matrix[(r1 + 1) % 5][c1];
            cipher[i + 1] = matrix[(r2 + 1) % 5][c2];
        }
        else
        {
            cipher[i] = matrix[r1][c2];
            cipher[i + 1] = matrix[r2][c1];
        }
    }

    cipher[length] = '\0';

    printf("\nENCRYPTED TEXT: %s", cipher);

    for (i = 0; i < length; i += 2)
    {
        a = cipher[i];
        b = cipher[i + 1];

        for (j = 0; j < 5; j++)
        {
            for (k = 0; k < 5; k++)
            {
                if (matrix[j][k] == a)
                {
                    r1 = j;
                    c1 = k;
                }

                if (matrix[j][k] == b)
                {
                    r2 = j;
                    c2 = k;
                }
            }
        }

        if (r1 == r2)
        {
            decrypted[i] = matrix[r1][(c1 + 4) % 5];
            decrypted[i + 1] = matrix[r2][(c2 + 4) % 5];
        }
        else if (c1 == c2)
        {
            decrypted[i] = matrix[(r1 + 4) % 5][c1];
            decrypted[i + 1] = matrix[(r2 + 4) % 5][c2];
        }
        else
        {
            decrypted[i] = matrix[r1][c2];
            decrypted[i + 1] = matrix[r2][c1];
        }
    }

    decrypted[length] = '\0';

    printf("\nDECRYPTED TEXT: %s\n", decrypted);

    return 0;
    }




Output:


<img width="738" height="550" alt="image" src="https://github.com/user-attachments/assets/acac080c-3b4f-4187-a893-c6bb34e5c31c" />
<img width="361" height="471" alt="image" src="https://github.com/user-attachments/assets/c6a61935-fa54-4b13-8218-5b216967e482" />
<img width="543" height="732" alt="image" src="https://github.com/user-attachments/assets/edd3f52f-06b5-43a2-8b24-2be002e16409" />
<img width="345" height="452" alt="image" src="https://github.com/user-attachments/assets/f0c04289-3ec7-48d6-9404-86cf518f1807" />
<img width="341" height="255" alt="image" src="https://github.com/user-attachments/assets/4b69569c-ca21-404a-a8c1-0166c9d84956" />
<img width="557" height="653" alt="image" src="https://github.com/user-attachments/assets/dc0dcd50-c233-4969-b9d6-e53262096806" />


RESULT :
Thus, the C program for implementing the Playfair Cipher was successfully written and executed. The program generated the 5×5 key table, processed the plaintext into valid diagrams, and correctly applied the Playfair encryption rules to produce the cipher text. It also successfully decrypted the cipher text back to the original message, verifying the correctness of the implementation.

