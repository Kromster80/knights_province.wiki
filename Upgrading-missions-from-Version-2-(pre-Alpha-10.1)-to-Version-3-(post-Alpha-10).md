To upgrade static mission script (.DAT) following changes need to be made:

 - Change VERSION in the header to 3;
 - Add HAND_ACTIVATE command after HAND_ALLOW_AI / HAND_ALLOW_HUMAN. No parameters needed;
 - If you have a sparring hand (only HAND_ALLOW_AI), then add HAND_AI_CHARACTER command after HAND_ACTIVATE with parameter (0 for Story AI character, 1 for Custom AI character);