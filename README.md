#include <stdio.h>

int main()
{
    int choice;
    float battery, power;

    printf("========================================\n");
    printf("          MOBILE CHARGER SYSTEM\n");
    printf("========================================\n");

    printf("\nCharger Options:\n");
    printf("1. Connect Charger\n");
    printf("2. Check Battery Level\n");
    printf("3. Select Charging Mode\n");
    printf("4. Disconnect Charger\n");

    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    switch(choice)
    {
        case 1:
            printf("\nCharger connected successfully.\n");
            printf("Charging has started.\n");
            break;

        case 2:
            printf("\nEnter current battery percentage: ");
            scanf("%f", &battery);

            if(battery < 0 || battery > 100)
            {
                printf("Invalid battery percentage.\n");
            }
            else if(battery < 20)
            {
                printf("Battery is very low. Please connect the charger.\n");
            }
            else if(battery < 50)
            {
                printf("Battery is at a medium level.\n");
            }
            else if(battery < 80)
            {
                printf("Battery level is good.\n");
            }
            else if(battery < 100)
            {
                printf("Battery is almost full.\n");
            }
            else
            {
                printf("Battery is fully charged.\n");
            }
            break;

        case 3:
            printf("\nSelect Charging Mode:\n");
            printf("1. Normal Charging\n");
            printf("2. Fast Charging\n");
            printf("3. Power Saving Charging\n");

            printf("Enter charging mode: ");
            scanf("%d", &choice);

            switch(choice)
            {
                case 1:
                    power = 10;
                    printf("\nNormal charging selected.\n");
                    printf("Charging power: %.2f W\n", power);
                    break;

                case 2:
                    power = 25;
                    printf("\nFast charging selected.\n");
                    printf("Charging power: %.2f W\n", power);
                    break;

                case 3:
                    power = 5;
                    printf("\nPower saving charging selected.\n");
                    printf("Charging power: %.2f W\n", power);
                    break;

                default:
                    printf("\nInvalid charging mode.\n");
            }
            break;

        case 4:
            printf("\nCharger disconnected successfully.\n");
            printf("Charging has stopped.\n");
            break;

        default:
            printf("\nInvalid choice.\n");
    }

    printf("\n========================================\n");
    printf("       CHARGER SYSTEM PROGRAM END\n");
    printf("========================================\n");

    return 0;
}
