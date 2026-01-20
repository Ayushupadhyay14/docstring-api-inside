# docstring-api-inside
how to write a doc string on inside a api




 """
    Weekly Attendance Summary for Parents (WhatsApp Notification)
    This endpoint generates a weekly attendance report for all students
    and optionally sends it to their parents via WhatsApp.
    The report covers the current week (Monday to Sunday).

    Parameters:
    - **send_notifications** (bool, optional):
        Set to True to send WhatsApp notifications to parents. Default is False.

    Returns:
    - **success** (bool): Indicates if the API call was successful.
    - **notifications_triggered** (bool): True if WhatsApp notifications were queued.
    - **notified_user_ids** (list): List of user IDs who received notifications.
    - **data** (list): List of students with their attendance details:
        - student_id: UUID of the student
        - student_name: Full name of the student
        - father_contact: Father's contact number
        - user_id: Student's user ID
        - present_classes: Number of classes attended
        - absent_classes: Number of classes missed
        - total_classes: Total lectures in the week
        - channel: Communication channel ("WhatsApp")
    Notes:
    - The report automatically calculates attendance for the current week (Mon-Sun).
    - Students with no attendance records in this period will not appear in the response.
    - WhatsApp template: `parent_weekly_attendance_summary`
    - Template variables: student_name, total_lectures, present, absent
    """
