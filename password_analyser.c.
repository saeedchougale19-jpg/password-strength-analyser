
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main()
{
    char password[100];

    int upper = 0;
    int lower = 0;
    int digit = 0;
    int special = 0;
    int score = 0;

    printf("====================================\n");
    printf("      PASSWORD STRENGTH ANALYSER\n");
    printf("====================================\n");

    printf("\nEnter your password: ");
    fgets(password, sizeof(password), stdin);

    // Remove newline character
    password[strcspn(password, "\n")] = '\0';

    int length = strlen(password);

    // Check password characters
    for (int i = 0; i < length; i++)
    {
        unsigned char ch = (unsigned char)password[i];

        if (isupper(ch))
        {
            upper = 1;
        }
        else if (islower(ch))
        {
            lower = 1;
        }
        else if (isdigit(ch))
        {
            digit = 1;
        }
        else if (!isspace(ch))
        {
            special = 1;
        }
    }

    // Check password length
    if (length >= 8)
        score++;

    if (length >= 12)
        score++;

    // Add points for character types
    score += upper;
    score += lower;
    score += digit;
    score += special;

    // Display results
    printf("\n========== ANALYSIS ==========\n");

    printf("Password Length : %d\n", length);
    printf("Uppercase       : %s\n", upper ? "Yes" : "No");
    printf("Lowercase       : %s\n", lower ? "Yes" : "No");
    printf("Numbers         : %s\n", digit ? "Yes" : "No");
    printf("Special Chars   : %s\n", special ? "Yes" : "No");

    printf("\nStrength Score  : %d/6\n", score);

    if (score <= 2)
    {
        printf("Password Strength: WEAK\n");
    }
    else if (score <= 4)
    {
        printf("Password Strength: MEDIUM\n");
    }
    else
    {
        printf("Password Strength: STRONG\n");
    }

    // Suggestions
    printf("\n========== SUGGESTIONS ==========\n");

    if (length < 12)
        printf("- Use at least 12 characters.\n");

    if (!upper)
        printf("- Add uppercase letters.\n");

    if (!lower)
        printf("- Add lowercase letters.\n");

    if (!digit)
        printf("- Add numbers.\n");

    if (!special)
        printf("- Add special characters.\n");

    if (score == 6)
        printf("Excellent! All basic criteria are satisfied.\n");

    printf("\n====================================\n");

    return 0;
}
