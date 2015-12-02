# Adapter Use Case

This is a Use Case for the **Pull Up Precondition** Java Contract Refactoring. 

## Initial Condition

Currently a Banking Application supports multiple Back Office Systems by using the Adapter design pattern to provide a common interface. Currently the only constraint on an `accountNumber` passed to the `getAccount` method is that it is a non null string. 

![](/raw-attachment/wiki/RefactoringAdapterUseCase/AdapterExample.png)
    
    /**
     * Interface for the BackOffice Adapters.  (Using an abstract class so I can
     * write the contracts inline).
     */
    public abstract class BackOfficeAdapter {
        /**
         * Return the account for the given number.
         * @param accountNumber the number of the account
         * @return the account for the given number.
         */
        public Account getAccount(String accountNumber) {
            JC.requires(accountNumber != null);
            JC.ensures(
                JC.implies(
                    JC.<Account>result() != null, 
                    JC.<Account>result().getAccountNumber().equals(accountNumber)));
            
            return null;
        }
    }
    
    /**
     * Provides adapter for the BasicBackOffice.
     */
    public class BackOfficeAdapterA extends BackOfficeAdapter {
        public Account getAccount(String accountNumber) {
            Account account = null;
            // Find account
            return account;
        }
    }
    

## Problem

A new Back Office System is being integrated with the product. So a new `BackOfficeAdapter` class is created to provide the integration. A static checker (like ESC2) shows an error. A precondition of the `find` method in this new system is that account numbers be at least 8 digits long. This is a fundamental property of the new system, to address the problem the engineer must add the same precondition to the `getAccount` method of the adapter. However this breaks the Liskov substitution principle the `NewBackOfficeAdapter` requires more of the client than `BackOfficeAdapter`. 
    
    /**
     * New back office system.
     */
    public class NewBackOffice {
        /**
         * Find the details for the given account number or null if no 
         * account exists.
         * 
         * @param accountNumber the account number to find, (it must be at least 8 digits long).
         * 
         * @return array of account details.
         */
        String [] find(String accountNumber) {
            JC.requires(accountNumber != null && accountNumber.length() > 8);
            
            String [] details = null;
            // Fill in details.
            return details;
        }
    }
    
    /**
     * Provides adapter for the NewBackOffice.
     */
    public class NewBackOfficeAdapter extends BackOfficeAdapter {
        public Account getAccount(String accountNumber) {
            // This precondition is imposed by the NewBackOffice.find method.
            JC.requires(accountNumber.length() > 8);
            
            String [] details = newBackOffice.find(accountNumber);
            Account account = null;
            if (details != null) {
                // Fill in details.
            }
            // Find account
            return account;
        }
        
        private NewBackOffice newBackOffice = new NewBackOffice();
    }
    

## Solution

The engineer examines the other `BackOfficeAdapter`s and finds that the current systems support this precondition too, so applies the Pull Up refactoring. The result of the engineer's examination is then backed up by static checking and unit tests with runtime checking. 

## After
    
    /**
     * Interface for the BackOffice Adapters.  (Using an abstract class so I can
     * write the contracts inline).
     */
    public abstract class BackOfficeAdapter {
        /**
         * Return the account for the given number.
         * @param accountNumber the number of the account
         * @return the account for the given number.
         */
        public Account getAccount(String accountNumber) {
            JC.requires(accountNumber != null);
            JC.requires(accountNumber.length() > 8); // Added precondition
            JC.ensures(
                JC.implies(
                    JC.<Account>result() != null, 
                    JC.<Account>result().getAccountNumber().equals(accountNumber)));
            
            return null;
        }
    }
    
    /**
     * Provides adapter for the NewBackOffice.
     */
    public class NewBackOfficeAdapter extends BackOfficeAdapter {
        public Account getAccount(String accountNumber) {        
            // Removed precondition.
            String [] details = newBackOffice.find(accountNumber);
            Account account = null;
            if (details != null) {
                // Fill in details.
            }
            // Find account
            return account;
        }
        
        private NewBackOffice newBackOffice = new NewBackOffice();
    }
    
