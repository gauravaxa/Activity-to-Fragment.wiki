  public void onClick(View v) {

if (v==btnScheduleInfo) {
    FragmentManager manager = getFragmentManager();
    FragmentTransaction trans = manager.beginTransaction();
    ScheduleInfoActivity frag = new ScheduleInfoActivity();
    trans.replace(android.R.id.content, frag);
    trans.commit();
}

//        Bundle bundle = new Bundle();
//        String myMessage = "Stackoverflow is cool!";
//        bundle.putString("message", myMessage);
//        ScheduleInfoActivity fragInfo = new ScheduleInfoActivity();
//        fragInfo.setArguments(bundle);
//
//        transaction.replace(R.id.btnScheduleInfo, fragInfo);
//
//        transaction.commit();
        if(v==btntdySchedule) {
            FragmentManager manager1 = getFragmentManager();
            FragmentTransaction trans1 = manager1.beginTransaction();
            TodayScheduleActivity frag1 = new TodayScheduleActivity();
            trans1.replace(android.R.id.content, frag1);
            trans1.commit();
        }

        if (v == btnLogout) {

            SessionManagement.logoutUser(getApplicationContext());
            //  context.getSharedPreferences("YOUR_PREFS", 0).edit().clear().commit();
            SharedPreferences preferences = getPreferences(0);
            SharedPreferences.Editor editor = preferences.edit();

            editor.clear();
            editor.commit();


            finish();
        }
    }