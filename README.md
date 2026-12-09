 c program link :https://onecompiler.com/c/45bk63pht

*STEP 1: GitHub App la enna pannanum*

1. GitHub App open pannu
2. *+* button -> *New Repository* click pannu
3. Name: `word-cloud-maker`
4. Description: `Word Cloud Maker in C - By Jayasri`
5. *Public* nu vechu *Create* pannu

*STEP 2: Itha 2 Files ah Upload Pannu*

*FILE 1: `main.c` - Itha copy pannu*
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main() {
    char paragraph[500] = "Jayasri Jayasri Jayasri Jayasri Jayasri Python Java Coding Friends College Fun";
    char words[100][50];
    int counts[100];
    int wordCount = 0;

    printf("WORD CLOUD MAKER\n");
    printf("Author: Jayasri\n");
    printf("\n---------- WORD CLOUD ----------\n");

    char *token = strtok(paragraph, " ");
    while (token != NULL) {
        for (int i = 0; token[i]; i++) {
            token[i] = tolower(token[i]);
        }
        int found = -1;
        for (int i = 0; i < wordCount; i++) {
            if (strcmp(words[i], token) == 0) {
                found = i;
                break;
            }
        }
        if (found != -1) {
            counts[found]++;
        } else {
            strcpy(words[wordCount], token);
            counts[wordCount] = 1;
            wordCount++;
        }
        token = strtok(NULL, " ");
    }

    for (int i = 0; i < wordCount - 1; i++) {
        for (int j = i + 1; j < wordCount; j++) {
            if (counts[j] > counts[i]) {
                int t = counts[i];
                counts[i] = counts[j];
                counts[j] = t;
                char temp[50];
                strcpy(temp, words[i]);
                strcpy(words[i], words[j]);
                strcpy(words[j], temp);
            }
        }
    }

    for (int i = 0; i < wordCount; i++) {
        printf("%s (%d) : ", words[i], counts[i]);
        for (int j = 0; j < counts[i] * 4; j++) {
            printf("*");
        }
        printf("\n");
    }

    printf("------------------------------\n");
    printf("Unique Words: %d\n", wordCount);
    printf("Most Repeated: %s\n", words[0]);
    printf("Done!\n");
    return 0;
}
*FILE 2: `README.md` - Itha copy pannu*
☁️ Word Cloud Maker - in C

**Author:** Jayasri

📝 Problem
Oru paragraph la entha word evlo thadava varuthu nu count panni,
athigama varra word ah perusa kaatanum. Ithu thaan Word Cloud.

💻 How to Run
```bash
gcc main.c -o wordcloud
./wordcloud
✨ Output
WORD CLOUD MAKER
Author: Jayasri
---------- WORD CLOUD ----------
jayasri (5) : ********************
python (1) : ****
java (1) : ****
🛠️ Concepts Used
- String Handling
- strtok()
- Array & Sorting
- tolower()

**STEP 3: GitHub App la Upload Panna**

1. Un repo la **Add file** -> **Upload files** click pannu
2. `main.c` file ah create panni paste pannu -> **Commit** pannu
3. Aprom `README.md` file ah create panni paste pannu -> **Commit** pannu

Avalo thaan da! Un **GitHub project ready!** 🔥

**Repo create pannitiya da? Link anuppu, naan paakaren!**
