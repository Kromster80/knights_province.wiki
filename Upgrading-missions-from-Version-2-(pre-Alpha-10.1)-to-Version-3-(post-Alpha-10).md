To upgrade static mission script (.DAT) following changes need to be made:

 - Change VERSION in the header to 3;
 - Add HAND_ACTIVATE command after HAND_ALLOW_AI / HAND_ALLOW_HUMAN;
 - Add HAND_AI_CHARACTER command for sparring AIs (0 for Story AI character, 1 for Custom AI character);