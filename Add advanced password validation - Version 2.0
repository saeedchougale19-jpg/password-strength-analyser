#include <stdio.h>
#include <string.h>
#include <ctype.h>

// Check uppercase letters
int checkUppercase(char password[])
{
    for (int i = 0; password[i] != '\0'; i++)
    {
        if (isupper((unsigned char)password[i]))
            return 1;
    }
    return 0;
}

// Check lowercase letters
int checkLowercase(char password[])
{
    for (int i = 0; password[i] != '\0'; i++)
    {
        if (islower((unsigned char)password[i]))
            return 1;
    }
    return 0;
}

// Check digits
int checkDigit(char password[])
{
    for (int i = 0; password[i] != '\0'; i++)
    {
        if (isdigit((unsigned char)password[i]))
            return 1;
    }
    return 0;
}

// Check special characters
int checkSpecial(char password[])
{
    for (int i = 0; password[i] != '\0'; i++)
    {
        unsigned char ch = (unsigned char)password[i];

        if (!isalnum(ch) && !isspace(ch))
            return 1;
    }
    return 0;
}

// Check whitespace
int checkWhitespace(char password[])
{
    for (int i = 0; password[i] != '\0'; i++)
    {
        if (isspace((unsigned char)password[i]))
            return 1;
    }
    return 0;
}

// Check consecutive repeated characters
int checkRepeated(char password[])
{
    for (int i = 0; password[i + 1] != '\0'; i++)
    {
        if (password[i] == password[i + 1])
            return 1;
    }
    return 0;
}

// Main function
int main()
{
    char password[100];

    int upper, lower, digit, special;
    int whitespace, repeated;
    int score = 0;

    printf("====================================\n");
    printf("       PASSWORD STRENGTH ANALYSER\n");
    printf("             VERSION 2.0\n");
    printf("====================================\n");

    printf("\nEnter your password: ");

    if (fgets(password, sizeof(password), stdin) == NULL)
        return 1;

    password[strcspn(password, "\n")] = '\0';

    int length = strlen(password);

    // Empty password validation
    if (length == 0)
    {
        printf("\nError: Password cannot be empty!\n");
        return 0;
    }

    // Call checking functions
    upper = checkUppercase(password);
    lower = checkLowercase(password);
    digit = checkDigit(password);
    special = checkSpecial(password);

    whitespace = checkWhitespace(password);
    repeated = checkRepeated(password);

    // Calculate score
    if (length >= 8)
        score++;

    if (length >= 12)
        score++;

    score += upper + lower + digit + special;

    // Display analysis
    printf("\n========== ANALYSIS ==========\n");

    printf("Password Length : %d\n", length);
    printf("Uppercase       : %s\n", upper ? "Yes" : "No");
    printf("Lowercase       : %s\n", lower ? "Yes" : "No");
    printf("Numbers         : %s\n", digit ? "Yes" : "No");
    printf("Special Chars   : %s\n", special ? "Yes" : "No");

    printf("Whitespace      : %s\n",
           whitespace ? "Detected" : "Not Detected");

    printf("Repeated Chars  : %s\n",
           repeated ? "Detected" : "Not Detected");

    printf("\nStrength Score  : %d/6\n", score);

    // Password classification
    if (length < 8 || whitespace)
    {
        printf("Password Strength: WEAK\n");
    }
    else if (score <= 4 || repeated)
    {
        printf("Password Strength: MEDIUM\n");
    }
    else
    {
        printf("Password Strength: STRONG\n");
    }

    // Suggestions
    printf("\n========== SUGGESTIONS ==========\n");

    if (length < 8)
        printf("- Use at least 8 characters.\n");

    if (length < 12)
        printf("- Prefer at least 12 characters.\n");

    if (!upper)
        printf("- Add uppercase letters.\n");

    if (!lower)
        printf("- Add lowercase letters.\n");

    if (!digit)
        printf("- Add numbers.\n");

    if (!special)
        printf("- Add special characters.\n");

    if (whitespace)
        printf("- Avoid spaces and whitespace.\n");

    if (repeated)
        printf("- Avoid consecutive repeated characters.\n");

    if (score == 6 && length >= 8 &&
        !whitespace && !repeated)
    {
        printf("Excellent! All basic criteria are satisfied.\n");
    }

    printf("\n====================================\n");

    return 0;
}
