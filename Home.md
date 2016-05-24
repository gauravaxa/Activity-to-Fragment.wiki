Welcome to the Activity-to-Fragment wiki!


if (v==btnScheduleInfo) {
    FragmentManager manager = getFragmentManager();
    FragmentTransaction trans = manager.beginTransaction();
    ScheduleInfoActivity frag = new ScheduleInfoActivity();
    trans.replace(android.R.id.content, frag);
    trans.commit();
}

