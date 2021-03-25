```c#
public class ProjectModel
    {
        //type prop and tab tab
        //represent state and behaviour of our application
        [Display(Name = "Project ID")]
        [Range(100000, 999999, ErrorMessage = "You need to enter a valid Project id")]
        public int ProjectId { get; set; }

        [Display(Name = "Project Name")]
        [Required(ErrorMessage = "You need to give your Project Name")]
        public string ProjectName { get; set; }

        [Display(Name = "Person In Charge")]
        [Required(ErrorMessage = "You need to give your Person In Charge")]
        public string Pic { get; set; }

        [Display(Name = "Password")]
        [Required(ErrorMessage = "You must have a password.")] 
        [DataType(DataType.Password)]
        [StringLength(100, MinimumLength = 10, ErrorMessage = "You need to provide a long enough password." )]
        public string Password { get; set; }

        [Display(Name = "Confrim Password")]
        [Compare("Password", ErrorMessage = "The Password and Confirm Password do not match.")]
        public string ConfirmPassword { get; set; } 

        [DataType(DataType.EmailAddress)] 
        [Display(Name = "Email Address")]
        [Required(ErrorMessage = "You need to give your Email address")]
        public string EmailAddress { get; set; }

        [Display(Name = "Confrim Email")]
        [Compare("EmailAddress", ErrorMessage = "The Email and Confirm Email must match.")]
        public string ConfirmEmail { get; set; }

    }
```