# simple-interest-calculator
function calculateSimpleInterest(principal, rate, time) {
  const interest = (principal * rate * time) / 100;
  const totalAmount = principal + interest;
  
  return {
    interest,
    totalAmount
  };
}
