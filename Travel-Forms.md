The TravelForm component is how users request travel reimbursements. It is rendered in the user dashboard if the user is logged in. It uses the `travelling_from` object, which is a property of userManager.userInfo.

`travelling_from.is_real` indicates if the user has toggled on the travel reimbursement checkbox; if it is false, only the empty checkbox is rendered. If it is true, the city selector and travel mode selectors will be available. Users can select any city which is stored in `travelling_from.formatted_address`; they can select 'bus', 'train', 'plane', or 'car' which are stored in `travelling_from.mode`.

Travel reimbursement changes are cached both locally and in LCS.