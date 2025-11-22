import React, { useEffect, useState } from "react";
import { base44 } from "@/api/base44Client";
import { useQuery } from "@tanstack/react-query";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Heart, Users, Award, ArrowRight, Sparkles, Clock, MapPin } from "lucide-react";
import { Link, useNavigate } from "react-router-dom";
import { createPageUrl } from "../utils";
import { motion } from "framer-motion";

export default function Home() {
  const navigate = useNavigate();
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const loadUser = async () => {
      try {
        const currentUser = await base44.auth.me();
        
        // If no user_type, send to onboarding
        if (!currentUser.user_type) {
          navigate(createPageUrl('Onboarding'));
          return;
        }
        
        setUser(currentUser);
        
        // Redirect seniors to their dashboard
        if (currentUser.user_type === 'senior') {
          navigate(createPageUrl('SeniorDashboard'));
        }
      } catch (error) {
        setUser(null);
      } finally {
        setLoading(false);
      }
    };
    loadUser();
  }, [navigate]);

  const { data: stats } = useQuery({
    queryKey: ['stats'],
    queryFn: async () => {
      const [tasks, volunteers, totalHours] = await Promise.all([
        base44.entities.Task.list(),
        base44.entities.User.list(),
        base44.entities.Task.list()
      ]);
      
      const completedTasks = tasks.filter(t => t.status === 'completed');
      const totalVolunteerHours = volunteers
        .filter(v => v.user_type === 'volunteer')
        .reduce((sum, v) => sum + (v.total_volunteer_hours || 0), 0);
      
      return {
        totalTasks: completedTasks.length,
        totalVolunteers: volunteers.filter(v => v.user_type === 'volunteer').length,
        totalHours: totalVolunteerHours
      };
    },
    initialData: { totalTasks: 0, totalVolunteers: 0, totalHours: 0 }
  });

  if (loading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-orange-500"></div>
      </div>
    );
  }

  if (!user) {
    return (
      <div className="min-h-screen bg-gradient-to-br from-orange-50 via-pink-50 to-purple-50">
        {/* Hero Section */}
        <div className="container mx-auto px-4 py-16">
          <motion.div
            initial={{ opacity: 0, y: 30 }}
            animate={{ opacity: 1, y: 0 }}
            className="text-center mb-16"
          >
            <div className="inline-flex items-center gap-2 bg-orange-100 px-4 py-2 rounded-full mb-6">
              <Sparkles className="w-5 h-5 text-orange-600" />
              <span className="text-orange-800 font-semibold">Building Communities Together</span>
            </div>
            
            <h1 className="text-5xl md:text-7xl font-bold mb-6 bg-gradient-to-r from-orange-600 via-pink-600 to-purple-600 bg-clip-text text-transparent">
              Helping Hearts Connect
            </h1>
            <p className="text-xl md:text-2xl text-gray-700 mb-4 max-w-3xl mx-auto">
              A warm community where seniors get the help they need and volunteers earn recognition for their kindness
            </p>
            <p className="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">
              From grocery shopping to tech help, companionship to home repairs - connect with verified volunteers who care
            </p>
            
            <div className="flex flex-col sm:flex-row gap-4 justify-center">
              <Button
                onClick={() => base44.auth.redirectToLogin()}
                className="bg-gradient-to-r from-orange-500 to-pink-500 hover:from-orange-600 hover:to-pink-600 text-white text-lg px-8 py-6 shadow-lg"
              >
                Sign Up / Log In <ArrowRight className="w-5 h-5 ml-2" />
              </Button>
            </div>
            <p className="text-sm text-gray-500 mt-4 text-center">
              New here? Sign up to get started. Already have an account? Log in to continue.
            </p>
          </motion.div>

          {/* Stats Section */}
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-16">
            <motion.div
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.2 }}
            >
              <Card className="bg-white/80 backdrop-blur border-2 hover:shadow-xl transition-all">
                <CardHeader>
                  <div className="flex items-center gap-3">
                    <div className="bg-orange-100 p-3 rounded-full">
                      <Heart className="w-8 h-8 text-orange-600" />
                    </div>
                    <div>
                      <CardTitle className="text-4xl font-bold text-orange-600">{stats.totalTasks}</CardTitle>
                      <p className="text-gray-600">Tasks Completed</p>
                    </div>
                  </div>
                </CardHeader>
              </Card>
            </motion.div>

            <motion.div
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.3 }}
            >
              <Card className="bg-white/80 backdrop-blur border-2 hover:shadow-xl transition-all">
                <CardHeader>
                  <div className="flex items-center gap-3">
                    <div className="bg-purple-100 p-3 rounded-full">
                      <Users className="w-8 h-8 text-purple-600" />
                    </div>
                    <div>
                      <CardTitle className="text-4xl font-bold text-purple-600">{stats.totalVolunteers}</CardTitle>
                      <p className="text-gray-600">Active Volunteers</p>
                    </div>
                  </div>
                </CardHeader>
              </Card>
            </motion.div>

            <motion.div
              initial={{ opacity: 0, y: 20 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ delay: 0.4 }}
            >
              <Card className="bg-white/80 backdrop-blur border-2 hover:shadow-xl transition-all">
                <CardHeader>
                  <div className="flex items-center gap-3">
                    <div className="bg-pink-100 p-3 rounded-full">
                      <Clock className="w-8 h-8 text-pink-600" />
                    </div>
                    <div>
                      <CardTitle className="text-4xl font-bold text-pink-600">{stats.totalHours}</CardTitle>
                      <p className="text-gray-600">Volunteer Hours</p>
                    </div>
                  </div>
                </CardHeader>
              </Card>
            </motion.div>
          </div>

          {/* How It Works */}
          <div className="max-w-6xl mx-auto">
            <h2 className="text-4xl font-bold text-center mb-4">How It Works</h2>
            <p className="text-center text-gray-600 text-lg mb-12">Simple steps to make a difference</p>

            <div className="grid md:grid-cols-2 gap-8 mb-16">
              <Card className="bg-gradient-to-br from-orange-50 to-pink-50 border-2 shadow-lg">
                <CardHeader>
                  <CardTitle className="text-2xl flex items-center gap-2 mb-4">
                    <Heart className="w-6 h-6 text-orange-600" />
                    For Seniors
                  </CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="flex gap-3">
                    <div className="bg-orange-200 text-orange-800 rounded-full w-8 h-8 flex items-center justify-center font-bold flex-shrink-0">1</div>
                    <div>
                      <p className="font-semibold text-lg">Post Your Request</p>
                      <p className="text-gray-600">Describe what you need help with - groceries, tech support, transportation, or companionship</p>
                    </div>
                  </div>
                  <div className="flex gap-3">
                    <div className="bg-orange-200 text-orange-800 rounded-full w-8 h-8 flex items-center justify-center font-bold flex-shrink-0">2</div>
                    <div>
                      <p className="font-semibold text-lg">Get Matched</p>
                      <p className="text-gray-600">Verified volunteers in your area will see your request and accept it</p>
                    </div>
                  </div>
                  <div className="flex gap-3">
                    <div className="bg-orange-200 text-orange-800 rounded-full w-8 h-8 flex items-center justify-center font-bold flex-shrink-0">3</div>
                    <div>
                      <p className="font-semibold text-lg">Receive Help</p>
                      <p className="text-gray-600">Your volunteer will contact you and help with your request</p>
                    </div>
                  </div>
                  <div className="flex gap-3">
                    <div className="bg-orange-200 text-orange-800 rounded-full w-8 h-8 flex items-center justify-center font-bold flex-shrink-0">4</div>
                    <div>
                      <p className="font-semibold text-lg">Leave a Review</p>
                      <p className="text-gray-600">Share your experience and help recognize great volunteers</p>
                    </div>
                  </div>
                </CardContent>
              </Card>

              <Card className="bg-gradient-to-br from-purple-50 to-blue-50 border-2 shadow-lg">
                <CardHeader>
                  <CardTitle className="text-2xl flex items-center gap-2 mb-4">
                    <Award className="w-6 h-6 text-purple-600" />
                    For Volunteers
                  </CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <div className="flex gap-3">
                    <div className="bg-purple-200 text-purple-800 rounded-full w-8 h-8 flex items-center justify-center font-bold flex-shrink-0">1</div>
                    <div>
                      <p className="font-semibold text-lg">Browse Requests</p>
                      <p className="text-gray-600">Find seniors who need help in your area, filtered by category and date</p>
                    </div>
                  </div>
                  <div className="flex gap-3">
                    <div className="bg-purple-200 text-purple-800 rounded-full w-8 h-8 flex items-center justify-center font-bold flex-shrink-0">2</div>
                    <div>
                      <p className="font-semibold text-lg">Accept & Connect</p>
                      <p className="text-gray-600">Accept a request that fits your schedule and reach out to coordinate</p>
                    </div>
                  </div>
                  <div className="flex gap-3">
                    <div className="bg-purple-200 text-purple-800 rounded-full w-8 h-8 flex items-center justify-center font-bold flex-shrink-0">3</div>
                    <div>
                      <p className="font-semibold text-lg">Complete & Track</p>
                      <p className="text-gray-600">Help the senior and log your hours automatically</p>
                    </div>
                  </div>
                  <div className="flex gap-3">
                    <div className="bg-purple-200 text-purple-800 rounded-full w-8 h-8 flex items-center justify-center font-bold flex-shrink-0">4</div>
                    <div>
                      <p className="font-semibold text-lg">Earn Recognition</p>
                      <p className="text-gray-600">Get badges, climb leaderboards, and build your volunteer profile</p>
                    </div>
                  </div>
                </CardContent>
              </Card>
            </div>

            {/* Categories Section */}
            <div className="bg-white rounded-2xl shadow-lg p-8">
              <h3 className="text-3xl font-bold text-center mb-8">Ways to Help</h3>
              <div className="grid grid-cols-2 md:grid-cols-4 gap-6">
                <div className="text-center">
                  <div className="bg-green-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-3">
                    <span className="text-3xl">🛒</span>
                  </div>
                  <p className="font-semibold">Groceries</p>
                </div>
                <div className="text-center">
                  <div className="bg-blue-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-3">
                    <span className="text-3xl">💻</span>
                  </div>
                  <p className="font-semibold">Technology</p>
                </div>
                <div className="text-center">
                  <div className="bg-purple-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-3">
                    <span className="text-3xl">🚗</span>
                  </div>
                  <p className="font-semibold">Transportation</p>
                </div>
                <div className="text-center">
                  <div className="bg-pink-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-3">
                    <span className="text-3xl">💬</span>
                  </div>
                  <p className="font-semibold">Companionship</p>
                </div>
                <div className="text-center">
                  <div className="bg-orange-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-3">
                    <span className="text-3xl">🔧</span>
                  </div>
                  <p className="font-semibold">Home Repair</p>
                </div>
                <div className="text-center">
                  <div className="bg-red-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-3">
                    <span className="text-3xl">🏥</span>
                  </div>
                  <p className="font-semibold">Medical Assist</p>
                </div>
                <div className="text-center">
                  <div className="bg-yellow-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-3">
                    <span className="text-3xl">🐕</span>
                  </div>
                  <p className="font-semibold">Pet Care</p>
                </div>
                <div className="text-center">
                  <div className="bg-gray-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-3">
                    <span className="text-3xl">✨</span>
                  </div>
                  <p className="font-semibold">And More</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    );
  }

  // Logged in user view (volunteers only)
  return (
    <div className="min-h-screen bg-gradient-to-br from-orange-50 via-pink-50 to-purple-50 p-6">
      <div className="container mx-auto max-w-6xl">
        <motion.div
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          className="mb-8"
        >
          <h1 className="text-4xl font-bold mb-2">
            Welcome back, {user.full_name}! 👋
          </h1>
          <p className="text-xl text-gray-600">
            Ready to make a difference today?
          </p>
        </motion.div>

        <div className="grid md:grid-cols-2 gap-6">
          {user.user_type === 'volunteer' && (
            <>
              <Link to={createPageUrl('BrowseTasks')}>
                <Card className="hover:shadow-xl transition-all cursor-pointer h-full bg-gradient-to-br from-orange-100 to-pink-100 border-2">
                  <CardHeader>
                    <CardTitle className="text-2xl flex items-center gap-2">
                      <MapPin className="w-8 h-8 text-orange-600" />
                      Browse Requests
                    </CardTitle>
                  </CardHeader>
                  <CardContent>
                    <p className="text-lg text-gray-700">Find seniors who need help in your area</p>
                  </CardContent>
                </Card>
              </Link>

              <Link to={createPageUrl('Profile')}>
                <Card className="hover:shadow-xl transition-all cursor-pointer h-full bg-gradient-to-br from-purple-100 to-blue-100 border-2">
                  <CardHeader>
                    <CardTitle className="text-2xl flex items-center gap-2">
                      <Award className="w-8 h-8 text-purple-600" />
                      My Progress
                    </CardTitle>
                  </CardHeader>
                  <CardContent>
                    <p className="text-lg text-gray-700">View your stats, badges, and achievements</p>
                  </CardContent>
                </Card>
              </Link>

              <Link to={createPageUrl('Leaderboard')}>
                <Card className="hover:shadow-xl transition-all cursor-pointer h-full bg-gradient-to-br from-yellow-100 to-orange-100 border-2">
                  <CardHeader>
                    <CardTitle className="text-2xl flex items-center gap-2">
                      <Users className="w-8 h-8 text-yellow-600" />
                      Leaderboard
                    </CardTitle>
                  </CardHeader>
                  <CardContent>
                    <p className="text-lg text-gray-700">See top volunteers in the community</p>
                  </CardContent>
                </Card>
              </Link>

              <Link to={createPageUrl('Forum')}>
                <Card className="hover:shadow-xl transition-all cursor-pointer h-full bg-gradient-to-br from-pink-100 to-purple-100 border-2">
                  <CardHeader>
                    <CardTitle className="text-2xl flex items-center gap-2">
                      <Heart className="w-8 h-8 text-pink-600" />
                      Community Forum
                    </CardTitle>
                  </CardHeader>
                  <CardContent>
                    <p className="text-lg text-gray-700">Share stories and connect with others</p>
                  </CardContent>
                </Card>
              </Link>
            </>
          )}
        </div>
      </div>
    </div>
  );
}
