1. Remove VIP on old master
2. Stopping old master
3. Starting old master as shadow
4. Checking that transaction number of the new master (still a shadow) is the highest (best scenario: equal on all shadows)
5. Promote new master 
6. Add VIP on new master (still a shadow)