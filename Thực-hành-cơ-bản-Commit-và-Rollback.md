begin;
     select balance from accounts where account_id =1;
	 update accounts set balance = balance - 300 where account_id =1;
	 update accounts set balance = balance + 300 where account_id =2;
commit;
rollback;